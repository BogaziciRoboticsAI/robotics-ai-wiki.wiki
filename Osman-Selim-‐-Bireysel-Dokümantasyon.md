##### 2. görev
- Ekranın genişlik ve yüksekliği tkinker ile şu şekilde bulunabiliyor: 

```python
import tkinter as tk

root = tk.Tk()

# Get the screen width and height
screen_width = root.winfo_screenwidth()
screen_height = root.winfo_screenheight()

# Destroy the temporary window
root.destroy()
```
