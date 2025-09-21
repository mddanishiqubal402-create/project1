\\this is my first project
import requests
import tkinter as tk
from tkinter import messagebox
from PIL import Image, ImageTk
import io
API_KEY = "b4bd9960771ec617fdfa638b1cb010d8"
def get_weather():
    city = city_entry.get()
    if city == "":
        messagebox.showwarning("Warning", "Please enter a city name")
        return
    url = f"http://api.openweathermap.org/data/2.5/weather?q={city}&appid={API_KEY}&units=metric"
    response = requests.get(url)
    if response.status_code == 200:
        data = response.json()
        temp = data["main"]["temp"]
        desc = data["weather"][0]["description"].capitalize()
        city_name = data["name"]
        country = data["sys"]["country"]
        result_label.config(text=f"{city_name}, {country}\n{temp}°C\n{desc}")
        icon_code = data["weather"][0]["icon"]
        icon_url = f"http://openweathermap.org/img/wn/{icon_code}@2x.png"
        icon_response = requests.get(icon_url)
        if icon_response.status_code == 200:
            icon_data = icon_response.content
            icon_img = Image.open(io.BytesIO(icon_data))
            icon_img = icon_img.resize((100, 100))
            icon_photo = ImageTk.PhotoImage(icon_img)
            icon_label.config(image=icon_photo)
            icon_label.image = icon_photo
    else:
        messagebox.showerror("Error", "City not found!")
root = tk.Tk()
root.title("Weather App")
root.geometry("400x500")
root.resizable(False, False)
bg_img = Image.open(r"C:\Users\mddan\Downloads\Field with clouds _ Free Photo_files\field-with-clouds_1160-879(1).jpg")  
bg_img = bg_img.resize((400, 500))
bg_photo = ImageTk.PhotoImage(bg_img)
bg_label = tk.Label(root, image=bg_photo)
bg_label.place(x=0, y=0, relwidth=1, relheight=1)
title_label = tk.Label(root, text="🌤 Weather App", font=("Arial", 20, "bold"), bg="#5ECBE1", fg="white")
title_label.pack(pady=15)
city_entry = tk.Entry(root, font=("Arial", 14), justify="center", width=20, bd=2, relief="flat")
city_entry.pack(pady=10)
search_button = tk.Button(root, text="Get Weather", font=("Arial", 12, "bold"),
                          bg="#5E81AC", fg="white", relief="flat",
                          command=get_weather)
search_button.pack(pady=10)
icon_label = tk.Label(root, bg="#61D9E7")
icon_label.pack(pady=10)
result_label = tk.Label(root, text="", font=("Arial", 16, "bold"), bg="#4BCAE6", fg="#D8DEE9", justify="center")
result_label.pack(pady=20)
footer = tk.Label(root, text="Made by Danish", font=("Arial", 10), bg="#000000", fg="#F59B9B")
footer.pack(side="bottom", pady=10)
root.mainloop()
