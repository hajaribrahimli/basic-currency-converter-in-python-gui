import tkinter as tk

window = tk.Tk()
window.title('currency converter')
window.geometry('350x160')

tk.Label(window, text='amount').grid(row=0, column=0, padx=5, pady=5)

entry = tk.Entry(window)
entry.grid(row=0, column=1, padx=10, pady=10)


result_label=tk.Label(window, text='result')
result_label.grid(row=2,column=0, padx=5, pady=20)
def azn_to_usd():
    amount=float(entry.get())
    result=amount/1.7
    result_label.config(text=f'{amount} azn ={result:.2f} usd')

def usd_to_azn():
    amount=float(entry.get())
    result=amount*1.7
    result_label.config(text=f'{amount} usd = {result:.2f} azn')
    
btn1=tk.Button(window, text='convert azn to usd', command=azn_to_usd).grid(row=1, column=1)
btn2=tk.Button(window, text='convert usd to azn', command=usd_to_azn).grid(row=1, column=2)

window.mainloop()
