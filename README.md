import tkinter as tk
from tkinter import ttk, messagebox
import json
import os
from cadastro import abrir_cadastro

ARQUIVO_CLIENTES = "clientes.json"

modo_escuro = False
cores = {
    "bg": "#f0f0f0",
    "fg": "#000000",
    "btn_bg": "#dcdcdc",
    "btn_fg": "#000000"
}

def alternar_tema_dashboard(janela, widgets):
    global modo_escuro, cores
    modo_escuro = not modo_escuro
    cores = {
        "bg": "#1e1e1e" if modo_escuro else "#f0f0f0",
        "fg": "#ffffff" if modo_escuro else "#000000",
        "btn_bg": "#333333" if modo_escuro else "#dcdcdc",
        "btn_fg": "#ffffff" if modo_escuro else "#000000"
    }
    aplicar_tema_dashboard(janela, widgets)

def aplicar_tema_dashboard(janela, widgets):
    janela.configure(bg=cores["bg"])
    for w in widgets:
        if isinstance(w, tk.Button):
            w.configure(bg=cores["btn_bg"], fg=cores["btn_fg"], activebackground=cores["bg"])
        elif isinstance(w, tk.Label):
            w.configure(bg=cores["bg"], fg=cores["fg"])

def carregar_clientes(tree):
    for item in tree.get_children():
        tree.delete(item)

    if os.path.exists(ARQUIVO_CLIENTES):
        with open(ARQUIVO_CLIENTES, "r", encoding="utf-8") as f:
            try:
                clientes = json.load(f)
            except json.JSONDecodeError:
                clientes = []
    else:
        clientes = []

    for cliente in clientes:
        tree.insert("", "end", values=(
            cliente.get("id"),
            cliente.get("nome"),
            cliente.get("cpf"),
            cliente.get("email"),
            cliente.get("telefone"),
            cliente.get("endereco", ""),
            cliente.get("nascimento", "")
        ))

def excluir_cliente(tree):
    selecionado = tree.selection()
    if not selecionado:
        messagebox.showwarning("Aviso", "Selecione um cliente para excluir.")
        return

    item = tree.item(selecionado)
    cliente_id = item["values"][0]

    if os.path.exists(ARQUIVO_CLIENTES):
        with open(ARQUIVO_CLIENTES, "r", encoding="utf-8") as f:
            try:
                clientes = json.load(f)
            except json.JSONDecodeError:
                clientes = []
    else:
        clientes = []

    clientes = [c for c in clientes if c["id"] != cliente_id]
    with open(ARQUIVO_CLIENTES, "w", encoding="utf-8") as f:
        json.dump(clientes, f, ensure_ascii=False, indent=4)

    carregar_clientes(tree)
    messagebox.showinfo("Sucesso", "Cliente excluído com sucesso!")

def editar_cliente(tree):
    messagebox.showinfo("Editar", "Função de edição será implementada depois.")

def adicionar_cliente(tree, master):
    janela_cadastro = abrir_cadastro(master)
    master.wait_window(janela_cadastro)
    carregar_clientes(tree)

def abrir_dashboard(usuario):
    janela = tk.Tk()
    janela.title("Cadastro de Clientes")
    janela.geometry("900x450")
    janela.resizable(False, False)

    label_usuario = tk.Label(janela, text=f"Bem-vindo, {usuario}!", font=("Arial", 14))
    label_usuario.place(x=20, y=10)

    # Botões na parte superior
    btn_adicionar = tk.Button(janela, text="Adicionar", width=12, command=lambda: adicionar_cliente(tree, janela))
    btn_adicionar.place(x=400, y=10)

    btn_editar = tk.Button(janela, text="Editar", width=12, command=lambda: editar_cliente(tree))
    btn_editar.place(x=510, y=10)

    btn_excluir = tk.Button(janela, text="Excluir", width=12, command=lambda: excluir_cliente(tree))
    btn_excluir.place(x=620, y=10)

    btn_tema = tk.Button(janela, text="Alternar Tema", width=14, command=lambda: alternar_tema_dashboard(janela, widgets))
    btn_tema.place(x=730, y=10)

    colunas = ("id", "nome", "cpf", "email", "telefone", "endereco", "nascimento")
    tree = ttk.Treeview(janela, columns=colunas, show="headings", height=15)

    for coluna in colunas:
        tree.heading(coluna, text=coluna.upper())

    tree.column("id", width=40)
    tree.column("nome", width=120)
    tree.column("cpf", width=100)
    tree.column("email", width=150)
    tree.column("telefone", width=100)
    tree.column("endereco", width=180)
    tree.column("nascimento", width=100)

    tree.place(x=20, y=60)

    widgets = [label_usuario, btn_adicionar, btn_editar, btn_excluir, btn_tema]
    aplicar_tema_dashboard(janela, widgets)

    carregar_clientes(tree)
    janela.mainloop()

if __name__ == "__main__":
    abrir_dashboard("Nunes")
