# password-strength-tester
🔐 A Python Tkinter app to test and generate strong passwords. Features real-time strength feedback, progress bar, show/hide toggle, and customizable password generator with copy-to-clipboard support. Built with ttkbootstrap for a modern, user-friendly interface.


import tkinter as tk
from tkinter import ttk, Toplevel, messagebox
import re
import random
import pyperclip # type: ignore
import ttkbootstrap as ttkb  # type: ignore # Install using `pip install ttkbootstrap`

class PasswordTesterApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Enhanced Password Strength Tester")
        self.style = ttkb.Style("superhero")

        # Persistent settings
        self.settings = {
            "password_length": tk.IntVar(value=12),
            "include_uppercase": tk.BooleanVar(value=True),
            "include_lowercase": tk.BooleanVar(value=True),
            "include_numbers": tk.BooleanVar(value=True),
            "include_specials": tk.BooleanVar(value=True)
        }

        # Create the interface
        self.create_interface()

    def create_interface(self):
        # Password input
        ttkb.Label(self.root, text="Enter your password:", font=("Arial", 12)).pack(pady=5)
        self.password_entry = ttkb.Entry(self.root, show="*", width=30)
        self.password_entry.pack(pady=5)
        self.password_entry.bind("<KeyRelease>", self.check_password_strength)

        # Progress bar
        self.progress_bar = ttkb.Progressbar(self.root, orient="horizontal", length=200, mode="determinate")
        self.progress_bar.pack(pady=10)

        # Strength label
        self.strength_label = ttkb.Label(self.root, text="", font=("Arial", 12))
        self.strength_label.pack(pady=5)

        # Feedback label
        self.feedback_label = ttkb.Label(self.root, text="", font=("Arial", 10), foreground="yellow", justify="left")
        self.feedback_label.pack(pady=5)

        # Buttons
        self.toggle_visibility_button = ttkb.Button(self.root, text="Show Password", command=self.toggle_password_visibility)
        self.toggle_visibility_button.place(x=370,y=60)

        suggest_password_button = ttkb.Button(self.root, text="Suggest Password", command=self.suggest_password)
        suggest_password_button.pack(pady=5)

        clear_button = ttkb.Button(self.root, text="Clear", command=self.clear_fields)
        clear_button.pack(pady=5)

        # Security tip
        ttkb.Label(self.root, text="Tip: Use unique passwords for each account!", foreground="green", font=("Arial", 9)).pack(pady=10)

        # Settings section
        ttkb.Label(self.root, text="Password Suggestion Settings", font=("Arial", 12, "bold")).pack(pady=10)
        settings_frame = ttkb.Frame(self.root)
        settings_frame.pack(pady=10)

        # Password length setting
        ttkb.Label(settings_frame, text="Password Length:").grid(row=0, column=0, padx=5, pady=5)
        ttkb.Spinbox(settings_frame, from_=1, to=32, textvariable=self.settings["password_length"], width=5).grid(row=0, column=1, padx=5, pady=5)

        # Character type toggles
        ttkb.Checkbutton(settings_frame, text="Include Uppercase", variable=self.settings["include_uppercase"]).grid(row=1, column=0, padx=5, pady=5, sticky="w")
        ttkb.Checkbutton(settings_frame, text="Include Lowercase", variable=self.settings["include_lowercase"]).grid(row=2, column=0, padx=5, pady=5, sticky="w")
        ttkb.Checkbutton(settings_frame, text="Include Numbers", variable=self.settings["include_numbers"]).grid(row=3, column=0, padx=5, pady=5, sticky="w")
        ttkb.Checkbutton(settings_frame, text="Include Special Characters", variable=self.settings["include_specials"]).grid(row=4, column=0, padx=5, pady=5, sticky="w")

    def check_password_strength(self, event=None):
        password = self.password_entry.get()
        strength = 0
        feedback = []

        # Check conditions for strength
        if len(password) >= 8:
            strength += 1
        else:
            feedback.append("Password should be at least 8 characters long.")
        if re.search(r'[A-Z]', password):
            strength += 1
        else:
            feedback.append("Add at least one uppercase letter.")
        if re.search(r'[a-z]', password):
            strength += 1
        else:
            feedback.append("Add at least one lowercase letter.")
        if re.search(r'[0-9]', password):
            strength += 1
        else:
            feedback.append("Include at least one number.")
        if re.search(r'[!@#$%^&*(),.?\":{}|<>]', password):
            strength += 1
        else:
            feedback.append("Add at least one special character (!, @, #, etc.).")

        # Determine strength text
        strength_texts = ["Very Weak", "Weak", "Moderate", "Strong", "Very Strong"]
        self.progress_bar['value'] = (strength / 5) * 100
        self.strength_label.config(text=strength_texts[strength] if strength > 0 else "Very Weak")

        # Update feedback
        self.feedback_label.config(text="\n".join(feedback))

    def toggle_password_visibility(self):
        if self.password_entry.cget('show') == '*':
            self.password_entry.config(show='')
            self.toggle_visibility_button.config(text="Hide Password")
        else:
            self.password_entry.config(show='*')
            self.toggle_visibility_button.config(text="Show Password")

    def suggest_password(self):
        # Collect character types based on user preferences
        char_sets = {
            "include_uppercase": 'ABCDEFGHIJKLMNOPQRSTUVWXYZ',
            "include_lowercase": 'abcdefghijklmnopqrstuvwxyz',
            "include_numbers": '0123456789',
            "include_specials": '!@#$%^&*()'
        }
        selected_chars = ''.join(char_sets[key] for key, enabled in self.settings.items() if isinstance(enabled, tk.BooleanVar) and enabled.get())

        if not selected_chars:
            messagebox.showerror("Error", "No character types selected for password generation!")
            return

        password_length = self.settings["password_length"].get()
        suggested_password = ''.join(random.choices(selected_chars, k=password_length))

        # Display suggested password in a pop-up
        popup = Toplevel(self.root)
        popup.title("Suggested Password")
        popup.geometry("300x200")

        ttkb.Label(popup, text="Suggested Password:", font=("Arial", 12)).pack(pady=5)
        password_label = ttkb.Label(popup, text=suggested_password, font=("Arial", 12), foreground="green", wraplength=280)
        password_label.pack(pady=5)

        def copy_to_clipboard():
            pyperclip.copy(suggested_password)
            ttkb.Label(popup, text="Password copied to clipboard!", foreground="yellow", font=("Arial", 10)).pack(pady=5)

        ttkb.Button(popup, text="Copy to Clipboard", command=copy_to_clipboard).pack(pady=5)
        ttkb.Button(popup, text="Close", command=popup.destroy).pack(pady=5)

    def clear_fields(self):
        self.password_entry.delete(0, tk.END)
        self.progress_bar['value'] = 0
        self.strength_label.config(text="")
        self.feedback_label.config(text="")

if __name__ == "__main__":
    root = tk.Tk()
    app = PasswordTesterApp(root)
    root.mainloop()
