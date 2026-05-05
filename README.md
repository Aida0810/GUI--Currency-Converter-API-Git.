import tkinter as tk
from tkinter import ttk, messagebox
import requests
import json
import os
from datetime import datetime

class CurrencyConverter:
    def __init__(self, root, api_key):
        self.root = root
        self.root.title("Конвертер валют")
        self.api_key = api_key
        self.history = []
        self.load_history()
        self.setup_ui()

    def setup_ui(self):
        # Выбор валют
        ttk.Label(self.root, text="Из:").grid(row=0, column=0, padx=5, pady=5)
        self.from_currency = ttk.Combobox(self.root, values=self.get_currencies())
        self.from_currency.set("USD")
        self.from_currency.grid(row=0, column=1, padx=5, pady=5)

        ttk.Label(self.root, text="В:").grid(row=1, column=0, padx=5, pady=5)
        self.to_currency = ttk.Combobox(self.root, values=self.get_currencies())
        self.to_currency.set("RUB")
        self.to_currency.grid(row=1, column=1, padx=5, pady=5)

        # Ввод суммы
        ttk.Label(self.root, text="Сумма:").grid(row=2, column=0, padx=5, pady=5)
        self.amount_entry = ttk.Entry(self.root)
        self.amount_entry.grid(row=2, column=1, padx=5, pady=5)

        # Кнопка конвертации
        self.convert_btn = ttk.Button(self.root, text="Конвертировать", command=self.convert)
        self.convert_btn.grid(row=3, column=0, columnspan=2, pady=10)

        # Результат
        self.result_label = ttk.Label(self.root, text="")
        self.result_label.grid(row=4, column=0, columnspan=2, pady=5)

        # История
        ttk.Label(self.root, text="История:").grid(row=5, column=0, columnspan=2, pady=10)
        self.history_tree = ttk.Treeview(self.root, columns=("From", "To", "Amount", "Result", "Date"), show="headings")
        self.history_tree.heading("From", text="Из")
        self.history_tree.heading("To", text="В")
        self.history_tree.heading("Amount", text="Сумма")
        self.history_tree.heading("Result", text="Результат")
        self.history_tree.heading("Date", text="Дата")
        self.history_tree.grid(row=6, column=0, columnspan=2, padx=5, pady=5)

        # Кнопка очистки истории
        self.clear_btn = ttk.Button(self.root, text="Очистить историю", command=self.clear_history)
        self.clear_btn.grid(row=7, column=0, columnspan=2, pady=5)

        self.update_history_display()

    def get_currencies(self):
        # Список популярных валют
        return ["USD", "EUR", "GBP", "JPY", "CAD", "AUD", "CHF", "CNY", "RUB"]

    def convert(self):
        try:
            amount = float(self.amount_entry.get())
            if amount <= 0:
                messagebox.showerror("Ошибка", "Сумма должна быть положительным числом")
                return

            from_curr = self.from_currency.get()
            to_curr = self.to_currency.get()

            rate = self.get_exchange_rate(from_curr, to_curr)
            result = amount * rate

            # Форматирование результата
            formatted_result = f"{result:,.2f}"

            self.result_label.config(text=f"{amount} {from_curr} = {formatted_result} {to_curr}")

            # Добавление в историю
            record = {
                "from": from_curr,
                "to": to_curr,
                "amount": amount,
                "result": result,
                "date": datetime.now().strftime("%Y-%m-%d %H:%M:%S")
            }
            self.history.append(record)
            self.save_history()
            self.update_history_display()

        except ValueError:
            messagebox.showerror("Ошибка", "Введите корректную сумму")
        except Exception as e:
            messagebox.showerror("Ошибка API", f"Не удалось получить курс: {e}")

    def get_exchange_rate(self, base_currency, target_currency):
        url = f"https://api.exchangerate-api.com/v4/latest/{base_currency}"
        response = requests.get(url)
        data = response.json()
        return data['rates'][target_currency]

    def save_history(self):
        with open("history.json", "w", encoding="utf-8") as f:
            json.dump(self.history, f, ensure_ascii=False, indent=2)

    def load_history(self):
        if os.path.exists("history.json"):
            try:
                with open("history.json", "r", encoding="utf-8") as f:
                    self.history = json.load(f)
            except (json.JSONDecodeError, IOError):
                self.history = []

    def update_history_display(self):
        for item in self.history_tree.get_children():
            self.history_tree.delete(item)
        for record in self.history:
            self.history_tree.insert("", "end", values=(
                record["from"],
                record["to"],
                f"{record['amount']:,.2f}",
                f"{record['result']:,.2f}",
                record["date"]
            ))

    def clear_history(self):
        if messagebox.askyesno("Подтверждение", "Очистить всю историю?"):
            self.history.clear()
            self.save_history()
            self.update_history_display()

# Запуск приложения
if __name__ == "__main__":
    root = tk.Tk()
    # Замените 'your_api_key_here' на реальный API‑ключ
    app = CurrencyConverter(root, api_key="your_api_key_here")
    root.mainloop()
