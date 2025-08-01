import tkinter as tk
from tkinter import messagebox
import json
import os

ARQUIVO_CLIENTES = "clientes.json"

# Tema global
modo_escuro = False
cores = {
    "bg": "#f0f0f0",
    "fg": "#000000",
    "btn_bg": "#dcdcdc",
    "btn_fg": "#000000"
}

def gerar_novo_id(clientes):
    if not clientes:
        return 1
    else:
        return max(c["id"] for c in clientes) + 1

def salvar_cliente(nome, cpf, email, telefone, nascimento, endereco, janela):
    if not nome.strip():
        messagebox.showerror("Erro", "O campo Nome não pode estar vazio!")
        return
    elif not cpf.strip():
        messagebox.showerror("Erro", "O campo CPF não pode estar vazio!")
        return
    elif not email.strip():
        messagebox.showerror("Erro", "O campo E-mail não pode estar vazio!")
        return
    elif not telefone.strip():
        messagebox.showerror("Erro", "O campo Telefone não pode estar vazio!")
        return
    elif not nascimento.strip():
        messagebox.showerror("Erro", "O campo Nascimento não pode estar vazio!")
        return
    elif not endereco.strip():
        messagebox.showerror("Erro", "O campo Endereço não pode estar vazio!")
        return

    if os.path.exists(ARQUIVO_CLIENTES):
        with open(ARQUIVO_CLIENTES, "r", encoding="utf-8") as f:
            try:
                clientes = json.load(f)
            except json.JSONDecodeError:
                clientes = []
    else:
        clientes = []

    novo_id = gerar_novo_id(clientes)

    cliente = {
        "id": novo_id,
        "nome": nome.strip(),
        "cpf": cpf.strip(),
        "email": email.strip(),
        "telefone": telefone.strip(),
        "nascimento": nascimento.strip(),
        "endereco": endereco.strip()
    }

    clientes.append(cliente)
    with open(ARQUIVO_CLIENTES, "w", encoding="utf-8") as f:
        json.dump(clientes, f, ensure_ascii=False, indent=4)

    messagebox.showinfo("Sucesso", f"Cliente ID {novo_id} cadastrado com sucesso!")
    janela.destroy()

def aplicar_tema(janela, widgets):
    janela.configure(bg=cores["bg"])
    for w in widgets:
        if isinstance(w, tk.Button):
            w.configure(bg=cores["btn_bg"], fg=cores["btn_fg"], activebackground=cores["bg"])
        else:
            w.configure(bg=cores["bg"], fg=cores["fg"])

def alternar_tema(janela, widgets):
    global modo_escuro
    modo_escuro = not modo_escuro

    if modo_escuro:
        cores["bg"] = "#1e1e1e"
        cores["fg"] = "#ffffff"
        cores["btn_bg"] = "#333333"
        cores["btn_fg"] = "#ffffff"
    else:
        cores["bg"] = "#f0f0f0"
        cores["fg"] = "#000000"
        cores["btn_bg"] = "#dcdcdc"
        cores["btn_fg"] = "#000000"

    aplicar_tema(janela, widgets)

def abrir_cadastro(master=None):
    cadastro = tk.Toplevel(master)
    cadastro.title("Cadastro de Cliente")
    cadastro.geometry("400x380")
    cadastro.resizable(False, False)

    label_nome = tk.Label(cadastro, text="Nome:")
    entry_nome = tk.Entry(cadastro, width=30)

    label_cpf = tk.Label(cadastro, text="CPF:")
    entry_cpf = tk.Entry(cadastro, width=30)

    label_email = tk.Label(cadastro, text="E-mail:")
    entry_email = tk.Entry(cadastro, width=30)

    label_telefone = tk.Label(cadastro, text="Telefone:")
    entry_telefone = tk.Entry(cadastro, width=30)

    label_nascimento = tk.Label(cadastro, text="Nascimento (dd/mm/aaaa):")
    entry_nascimento = tk.Entry(cadastro, width=30)

    label_endereco = tk.Label(cadastro, text="Endereço:")
    entry_endereco = tk.Entry(cadastro, width=30)

    botao_salvar = tk.Button(
        cadastro,
        text="Salvar",
        command=lambda: salvar_cliente(
            entry_nome.get(),
            entry_cpf.get(),
            entry_email.get(),
            entry_telefone.get(),
            entry_nascimento.get(),
            entry_endereco.get(),
            cadastro
        )
    )

    botao_tema = tk.Button(
        cadastro,
        text="Alternar Tema",
        command=lambda: alternar_tema(cadastro, widgets)
    )

    # Posicionamento
    label_nome.place(x=20, y=20)
    entry_nome.place(x=180, y=20)

    label_cpf.place(x=20, y=60)
    entry_cpf.place(x=180, y=60)

    label_email.place(x=20, y=100)
    entry_email.place(x=180, y=100)

    label_telefone.place(x=20, y=140)
    entry_telefone.place(x=180, y=140)

    label_nascimento.place(x=20, y=180)
    entry_nascimento.place(x=180, y=180)

    label_endereco.place(x=20, y=220)
    entry_endereco.place(x=180, y=220)

    botao_salvar.place(x=160, y=270)
    botao_tema.place(x=145, y=310)

    widgets = [
        label_nome, entry_nome, label_cpf, entry_cpf,
        label_email, entry_email, label_telefone, entry_telefone,
        label_nascimento, entry_nascimento, label_endereco, entry_endereco,
        botao_salvar, botao_tema
    ]

    aplicar_tema(cadastro, widgets)
    return cadastro

