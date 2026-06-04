# trabalho-de-rad
import tkinter as tk
from anthropic import An # pyright: ignore[reportMissingImports]

# SUA CHAVE DA API
API_KEY = "DIGITE SUA CHAVE API AQUI!!"

# Conexão com a Ia do Claude
client = an.Client(api_key=API_KEY)

class ChatIA(tk.Tk):
 def __init__(self):
        super().__init__()
        self.title("Chat com IA")
        self.geometry("600x500")

        # Texto  de instrução
        tk.Label(self, text="Digite seu prompt:").pack(pady=5)

        # Campo de entrada
        self.entrada = tk.Entry(self, width=60)
        self.entrada.pack(pady=10)

        # Botão
        tk.Button(self, text="Enviar", command=self.enviar_prompt).pack()

        # Área de resposta
        self.resposta = tk.Text(self, width=60, height=15)
        self.resposta.pack(pady=10)

 def enviar_prompt(self):

        prompt = self.entrada.get()

        self.resposta.delete("1.0", tk.END)
        self.resposta.insert(tk.END, "Pensando...")

        try:

            resposta = client.models.generate_content(
                model="claude-opus-4-8",
                contents=prompt
            )

            self.resposta.delete("1.0", tk.END)
            self.resposta.insert(tk.END, resposta.text)

        except Exception as erro:
          self.resposta.delete("1.0", tk.END)
          self.resposta.insert(tk.END, f"Erro: {erro}")


if __name__ == "__main__":

    app = ChatIA()
    app.mainloop()
