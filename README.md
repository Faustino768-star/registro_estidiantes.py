import tkinter as tk
from tkinter import ttk, messagebox

# Crear ventana principal
ventana = tk.Tk()
ventana.title("Sistema de Registro de Estudiantes")
ventana.geometry("650x650")
ventana.resizable(False, False)
ventana.configure(bg="#EAF2F8")

# Titulo principal
titulo = tk.Label(
    ventana,
    text="REGISTRO DE ESTUDIANTES",
    font=("Arial", 18, "bold"),
    bg="#EAF2F8",
    fg="#154360"
)
titulo.grid(row=0, column=0, columnspan=2, pady=20)

# Variables
nombre = tk.StringVar()
matricula = tk.StringVar()
carrera = tk.StringVar()
turno = tk.StringVar(value="Matutino")

# Nombre
tk.Label(ventana, text="Nombre completo:",
         bg="#EAF2F8").grid(row=1, column=0, padx=15, pady=10, sticky="w")

tk.Entry(ventana, textvariable=nombre, width=35).grid(
    row=1, column=1, padx=15, pady=10, sticky="w"
)

# Matricula
tk.Label(ventana, text="Matrícula:",
         bg="#EAF2F8").grid(row=2, column=0, padx=15, pady=10, sticky="w")

tk.Entry(ventana, textvariable=matricula, width=35).grid(
    row=2, column=1, padx=15, pady=10, sticky="w"
)

# Combobox
tk.Label(ventana, text="Carrera:",
         bg="#EAF2F8").grid(row=3, column=0, padx=15, pady=10, sticky="w")

combo_carrera = ttk.Combobox(
    ventana,
    textvariable=carrera,
    values=["Informática", "Contabilidad", "Administración", "Derecho"],
    state="readonly",
    width=32
)
combo_carrera.grid(row=3, column=1, padx=15, pady=10, sticky="w")
combo_carrera.current(0)

# Radiobutton
tk.Label(ventana, text="Turno:",
         bg="#EAF2F8").grid(row=4, column=0, padx=15, pady=10, sticky="w")

marco_turno = tk.Frame(ventana, bg="#EAF2F8")
marco_turno.grid(row=4, column=1, padx=15, pady=10, sticky="w")

tk.Radiobutton(marco_turno, text="Matutino",
               variable=turno, value="Matutino",
               bg="#EAF2F8").grid(row=0, column=0)

tk.Radiobutton(marco_turno, text="Vespertino",
               variable=turno, value="Vespertino",
               bg="#EAF2F8").grid(row=0, column=1)

tk.Radiobutton(marco_turno, text="Nocturno",
               variable=turno, value="Nocturno",
               bg="#EAF2F8").grid(row=0, column=2)

# Checkbutton
tk.Label(ventana, text="Actividades:",
         bg="#EAF2F8").grid(row=5, column=0, padx=15, pady=10, sticky="w")

marco_actividades = tk.Frame(ventana, bg="#EAF2F8")
marco_actividades.grid(row=5, column=1, padx=15, pady=10, sticky="w")

deporte = tk.BooleanVar()
musica = tk.BooleanVar()
informatica = tk.BooleanVar()

tk.Checkbutton(marco_actividades, text="Deporte",
               variable=deporte, bg="#EAF2F8").grid(row=0, column=0)

tk.Checkbutton(marco_actividades, text="Música",
               variable=musica, bg="#EAF2F8").grid(row=0, column=1)

tk.Checkbutton(marco_actividades, text="Informática",
               variable=informatica, bg="#EAF2F8").grid(row=0, column=2)

# Listbox
tk.Label(ventana, text="Materias disponibles:",
         bg="#EAF2F8").grid(row=6, column=0, padx=15, pady=10, sticky="nw")

lista_materias = tk.Listbox(ventana, height=5, width=35,
                            selectmode=tk.MULTIPLE,
                            exportselection=False)

materias = [
    "Programación I",
    "Matemáticas",
    "Inglés",
    "Base de Datos",
    "Informática Básica"
]

for materia in materias:
    lista_materias.insert(tk.END, materia)

lista_materias.grid(row=6, column=1, padx=15, pady=10, sticky="w")


# Función para registrar
def registrar():

    if nombre.get().strip() == "" or matricula.get().strip() == "":
        messagebox.showwarning(
            "Advertencia",
            "Debes completar el nombre y la matrícula."
        )
        return

    actividades = []

    if deporte.get():
        actividades.append("Deporte")
    if musica.get():
        actividades.append("Música")
    if informatica.get():
        actividades.append("Informática")

    seleccionadas = lista_materias.curselection()
    materias_elegidas = [
        lista_materias.get(i) for i in seleccionadas
    ]

    informacion = (
        f"Nombre: {nombre.get()}\n"
        f"Matrícula: {matricula.get()}\n"
        f"Carrera: {carrera.get()}\n"
        f"Turno: {turno.get()}\n"
        f"Actividades: {', '.join(actividades) if actividades else 'Ninguna'}\n"
        f"Materias: {', '.join(materias_elegidas) if materias_elegidas else 'Ninguna'}"
    )

    messagebox.showinfo("Registro exitoso", informacion)


# Función para limpiar
def limpiar():

    nombre.set("")
    matricula.set("")
    carrera.set("Informática")
    turno.set("Matutino")

    deporte.set(False)
    musica.set(False)
    informatica.set(False)

    lista_materias.selection_clear(0, tk.END)

    messagebox.showinfo("Información", "Formulario limpiado correctamente.")


# Botones
marco_botones = tk.Frame(ventana, bg="#EAF2F8")
marco_botones.grid(row=7, column=0, columnspan=2, pady=25)

tk.Button(
    marco_botones,
    text="Registrar estudiante",
    command=registrar,
    bg="#2874A6",
    fg="white",
    font=("Arial", 10, "bold"),
    width=20
).grid(row=0, column=0, padx=10)

tk.Button(
    marco_botones,
    text="Limpiar formulario",
    command=limpiar,
    bg="#CB4335",
    fg="white",
    font=("Arial", 10, "bold"),
    width=20
).grid(row=0, column=1, padx=10)

# Mensaje inferior
tk.Label(
    ventana,
    text="Sistema desarrollado con Python y Tkinter",
    bg="#EAF2F8",
    fg="#566573",
    font=("Arial", 9)
).grid(row=8, column=0, columnspan=2, pady=10)

# Iniciar aplicación
ventana.mainloop()
