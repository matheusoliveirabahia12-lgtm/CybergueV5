#!/usr/bin/env python3
"""
hog_blue_combined.py
Unifica a simulação console + o painel "hog blue" (amarelo/preto).

Uso:
 - GUI (padrão): python hog_blue_combined.py
 - CLI: python hog_blue_combined.py --cli

Requisitos: Python 3.8+ (tkinter para GUI).
"""
from dataclasses import dataclass, field
from typing import Optional, List, Tuple
import math
import random
import sys
import argparse

# TIPO
Vec2 = Tuple[float, float]

# -------------------------
# Modelo: Brainrot e Player
# -------------------------
@dataclass
class Brainrot:
    id: int
    name: str
    pos: Vec2
    value: int
    picked_by: Optional[str] = None

@dataclass
class Player:
    name: str
    pos: Vec2
    invisible: bool = False
    invulnerable: bool = False
    inventory: List[Brainrot] = field(default_factory=list)

    def pick_brainrot(self, b: Brainrot, auto_invisible: bool = False) -> bool:
        if b.picked_by is None:
            b.picked_by = self.name
            self.inventory.append(b)
            if auto_invisible:
                self.invisible = True
            return True
        return False

# -------------------------
# Funções utilitárias
# -------------------------
def dist(a: Vec2, b: Vec2) -> float:
    return math.hypot(a[0] - b[0], a[1] - b[1])

def brainrots_behind_base(brainrots: List[Brainrot], base_pos: Vec2, base_forward: Vec2, threshold: float = 0.0) -> List[Brainrot]:
    bx, by = base_forward
    mag = math.hypot(bx, by)
    if mag == 0:
        return []
    fx, fy = bx / mag, by / mag
    result = []
    for b in brainrots:
        vx, vy = b.pos[0] - base_pos[0], b.pos[1] - base_pos[1]
        dot = vx * fx + vy * fy
        if dot < threshold:
            result.append(b)
    return result

def create_world(num_players=4, num_brainrots=8, seed=None):
    if seed is not None:
        random.seed(seed)
    players = []
    for i in range(num_players):
        players.append(Player(name=f"Player{i+1}", pos=(random.uniform(0, 80), random.uniform(0, 80))))
    brainrots = []
    for i in range(num_brainrots):
        brainrots.append(Brainrot(id=i, name=f"Brainrot{i+1}", pos=(random.uniform(0, 80), random.uniform(0, 80)), value=random.randint(100, 1000)))
    base_pos = (40.0, 40.0)
    base_forward = (1.0, 0.0)  # olhando para +X
    return players, brainrots, base_pos, base_forward

# -------------------------
# CLI: Menu interativo
# -------------------------
def show_names_and_values(players: List[Player], brainrots: List[Brainrot]):
    print("\nPlayers:")
    for p in players:
        print(f" - {p.name} pos={p.pos} invisible={p.invisible} invulnerable={p.invulnerable} inventory={[b.name for b in p.inventory]}")
    print("\nBrainrots:")
    for b in brainrots:
        owner = b.picked_by or "livre"
        print(f" - {b.name} id={b.id} pos={b.pos} value={b.value} picked_by={owner}")
    print("")

def show_distances_from(player: Player, players: List[Player]):
    print(f"\nDistâncias a partir de {player.name}:")
    for p in players:
        if p.name == player.name:
            continue
        print(f" - até {p.name}: {dist(player.pos, p.pos):.2f} unidades")
    print("")

def cli_menu():
    players, brainrots, base_pos, base_forward = create_world(seed=123)
    auto_invisible = False

    def select_player() -> Optional[Player]:
        print("\nSelecione um jogador:")
        for i, p in enumerate(players):
            print(f"{i+1}. {p.name} pos={p.pos} invisible={p.invisible} invul={p.invulnerable}")
        try:
            idx = int(input("Número (0 cancelar): ").strip())
        except:
            return None
        if idx <= 0 or idx > len(players):
            return None
        return players[idx - 1]

    def select_brainrot() -> Optional[Brainrot]:
        print("\nSelecione um Brainrot:")
        for i, b in enumerate(brainrots):
            owner = b.picked_by or "livre"
            print(f"{i+1}. {b.name} pos={b.pos} value={b.value} owner={owner}")
        try:
            idx = int(input("Número (0 cancelar): ").strip())
        except:
            return None
        if idx <= 0 or idx > len(brainrots):
            return None
        return brainrots[idx - 1]

    while True:
        print("\n--- hog blue (CLI) ---")
        print("1) Mostrar players e Brainrots")
        print("2) Selecionar jogador e alternar invisível")
        print("3) Selecionar jogador e alternar invulnerável")
        print("4) Jogador pegar Brainrot (com opção auto-invisível)")
        print("5) Ver Brainrots atrás da base")
        print("6) Ver distâncias de um jogador")
        print(f"7) Alternar auto-invisível ao pegar (atualmente {'ON' if auto_invisible else 'OFF'})")
        print("0) Sair")
        choice = input("Escolha: ").strip()
        if choice == "0":
            print("Encerrando CLI.")
            break
        elif choice == "1":
            show_names_and_values(players, brainrots)
        elif choice == "2":
            p = select_player()
            if p:
                p.invisible = not p.invisible
                print(f"{p.name} invisível = {p.invisible}")
        elif choice == "3":
            p = select_player()
            if p:
                p.invulnerable = not p.invulnerable
                print(f"{p.name} invulnerável = {p.invulnerable}")
        elif choice == "4":
            p = select_player()
            if not p:
                print("Nenhum jogador selecionado.")
                continue
            b = select_brainrot()
            if not b:
                print("Nenhum Brainrot selecionado.")
                continue
            ok = p.pick_brainrot(b, auto_invisible=auto_invisible)
            if ok:
                print(f"{p.name} pegou {b.name}. Auto invisível: {auto_invisible}")
            else:
                print(f"{p.name} não pôde pegar {b.name} (já pego por {b.picked_by}).")
        elif choice == "5":
            behind = brainrots_behind_base(brainrots, base_pos, base_forward, threshold=0.0)
            if not behind:
                print("Nenhum Brainrot atrás da base.")
            else:
                print("Brainrots atrás da base:")
                for b in behind:
                    print(f" - {b.name} pos={b.pos} value={b.value} owner={b.picked_by or 'livre'}")
        elif choice == "6":
            p = select_player()
            if p:
                show_distances_from(p, players)
        elif choice == "7":
            auto_invisible = not auto_invisible
            print(f"Auto-invisível ao pegar agora: {auto_invisible}")
        else:
            print("Opção inválida.")

# -------------------------
# GUI: Tkinter panel (hog blue)
# -------------------------
def run_gui():
    try:
        import tkinter as tk
        from tkinter import messagebox
    except Exception as e:
        print("Erro ao importar tkinter. Execute em modo CLI com --cli.")
        return

    class HogBluePanel(tk.Tk):
        def __init__(self):
            super().__init__()
            self.title("hog blue")
            self.configure(bg="#FFEB3B")  # amarelo
            self.geometry("920x560")
            self.resizable(False, False)

            # Mundo
            self.players, self.brainrots, self.base_pos, self.base_forward = create_world(seed=123)

            # Estado UI
            self.options_visible = True
            self.auto_invisible_var = tk.BooleanVar(value=False)

            self._build_ui()
            self._refresh_lists()

        def _build_ui(self):
            header = tk.Frame(self, bg="#000000", height=50)
            header.pack(fill="x")
            lbl = tk.Label(header, text="hog blue", bg="#000000", fg="#FFEB3B", font=("Segoe UI", 18, "bold"))
            lbl.pack(padx=10, pady=8, anchor="w")

            toggle_btn = tk.Button(header, text="Abrir/Fechar Opções", command=self._toggle_options, bg="#000000", fg="#FFEB3B", relief="raised")
            toggle_btn.pack(side="right", padx=10, pady=8)

            main_frame = tk.Frame(self, bg="#FFEB3B")
            main_frame.pack(fill="both", expand=True, padx=10, pady=10)

            self.options_frame = tk.Frame(main_frame, bg="#F7F59B", bd=2, relief="groove")
            self.options_frame.pack(side="left", fill="y", padx=(0,10))

            p_label = tk.Label(self.options_frame, text="Players", bg="#F7F59B", fg="#000000", font=("Segoe UI", 11, "bold"))
            p_label.pack(padx=6, pady=(6,0), anchor="w")
            self.players_listbox = tk.Listbox(self.options_frame, width=28, height=10, activestyle="none")
            self.players_listbox.pack(padx=6, pady=6)
            self.players_listbox.bind("<<ListboxSelect>>", lambda e: self._on_player_select())

            self.invisible_var = tk.BooleanVar(value=False)
            self.invulnerable_var = tk.BooleanVar(value=False)
            inv_chk = tk.Checkbutton(self.options_frame, text="Invisível", variable=self.invisible_var, bg="#F7F59B", command=self._toggle_invisible)
            inv_chk.pack(anchor="w", padx=8)
            invul_chk = tk.Checkbutton(self.options_frame, text="Invulnerável", variable=self.invulnerable_var, bg="#F7F59B", command=self._toggle_invulnerable)
            invul_chk.pack(anchor="w", padx=8)

            dist_btn = tk.Button(self.options_frame, text="Mostrar Distâncias", command=self._show_distances)
            dist_btn.pack(fill="x", padx=6, pady=(6,0))

            auto_chk = tk.Checkbutton(self.options_frame, text="Ficar invisível ao pegar", variable=self.auto_invisible_var, bg="#F7F59B")
            auto_chk.pack(anchor="w", padx=8, pady=(6,0))

            br_label = tk.Label(self.options_frame, text="Brainrots", bg="#F7F59B", fg="#000000", font=("Segoe UI", 11, "bold"))
            br_label.pack(padx=6, pady=(10,0), anchor="w")
            self.brainrots_listbox = tk.Listbox(self.options_frame, width=28, height=10, activestyle="none")
            self.brainrots_listbox.pack(padx=6, pady=6)
            self.brainrots_listbox.bind("<<ListboxSelect>>", lambda e: self._on_brainrot_select())

            pick_btn = tk.Button(self.options_frame, text="Pegar Brainrot (selecionado)", command=self._pick_selected_brainrot)
            pick_btn.pack(fill="x", padx=6, pady=(0,6))

            behind_btn = tk.Button(self.options_frame, text="Brainrots atrás da base", command=self._show_brainrots_behind_base)
            behind_btn.pack(fill="x", padx=6, pady=(0,6))

            refresh_btn = tk.Button(self.options_frame, text="Atualizar Listas", command=self._refresh_lists)
            refresh_btn.pack(fill="x", padx=6, pady=(0,6))

            right_frame = tk.Frame(main_frame, bg="#FFEB3B")
            right_frame.pack(side="left", fill="both", expand=True)

            info_frame = tk.Frame(right_frame, bg="#FFFDE7", bd=2, relief="sunken")
            info_frame.pack(fill="both", expand=True)

            self.info_text = tk.Text(info_frame, state="disabled", bg="#FFFFFF", wrap="word")
            self.info_text.pack(fill="both", expand=True, padx=6, pady=6)

            footer = tk.Frame(self, bg="#000000", height=30)
            footer.pack(fill="x")
            base_label = tk.Label(footer, text=f"Base pos={self.base_pos} forward={self.base_forward}", bg="#000000", fg="#FFEB3B")
            base_label.pack(side="left", padx=8)

        def _toggle_options(self):
            self.options_visible = not self.options_visible
            if self.options_visible:
                self.options_frame.pack(side="left", fill="y", padx=(0,10))
            else:
                self.options_frame.forget()

        def _refresh_lists(self):
            self.players_listbox.delete(0, "end")
            for p in self.players:
                inv = " (I)" if p.invisible else ""
                self.players_listbox.insert("end", f"{p.name}{inv} - pos={p.pos}")

            self.brainrots_listbox.delete(0, "end")
            for b in self.brainrots:
                owner = b.picked_by if b.picked_by else "livre"
                self.brainrots_listbox.insert("end", f"{b.name} - value={b.value} - {owner}")

            self._update_info_text("Listas atualizadas.")

        def _get_selected_player(self) -> Optional[Player]:
            sel = self.players_listbox.curselection()
            if not sel:
                return None
            idx = sel[0]
            return self.players[idx]

        def _get_selected_brainrot(self) -> Optional[Brainrot]:
            sel = self.brainrots_listbox.curselection()
            if not sel:
                return None
            idx = sel[0]
            return self.brainrots[idx]

        def _on_player_select(self):
            p = self._get_selected_player()
            if not p:
                return
            self.invisible_var.set(p.invisible)
            self.invulnerable_var.set(p.invulnerable)
            self._show_player_info(p)

        def _on_brainrot_select(self):
            b = self._get_selected_brainrot()
            if not b:
                return
            self._show_brainrot_info(b)

        def _toggle_invisible(self):
            p = self._get_selected_player()
            if not p:
                messagebox.showinfo("Seleção", "Selecione um jogador primeiro.")
                self.invisible_var.set(False)
                return
            p.invisible = self.invisible_var.get()
            self._refresh_lists()
            self._show_player_info(p)

        def _toggle_invulnerable(self):
            p = self._get_selected_player()
            if not p:
                messagebox.showinfo("Seleção", "Selecione um jogador primeiro.")
                self.invulnerable_var.set(False)
                return
            p.invulnerable = self.invulnerable_var.get()
            self._refresh_lists()
            self._show_player_info(p)

        def _pick_selected_brainrot(self):
            p = self._get_selected_player()
            b = self._get_selected_brainrot()
            if not p or not b:
                messagebox.showinfo("Seleção", "Selecione um jogador e um Brainrot.")
                return
            auto = self.auto_invisible_var.get()
            ok = p.pick_brainrot(b, auto_invisible=auto)
            if ok:
                self._update_info_text(f"{p.name} pegou {b.name}. Auto invisível: {auto}")
            else:
                self._update_info_text(f"{p.name} não pôde pegar {b.name} (já pego por {b.picked_by}).")
            self._refresh_lists()

        def _show_brainrots_behind_base(self):
            behind = brainrots_behind_base(self.brainrots, self.base_pos, self.base_forward, threshold=0.0)
            if not behind:
                self._update_info_text("Nenhum Brainrot atrás da base.")
                return
            txt = "Brainrots atrás da base:\n"
            for b in behind:
                txt += f" - {b.name} pos={b.pos} value={b.value} owner={b.picked_by or 'livre'}\n"
            self._update_info_text(txt)

        def _show_player_info(self, p: Player):
            txt = f"Player: {p.name}\n"
            txt += f" Pos: {p.pos}\n"
            txt += f" Invisível: {p.invisible}\n"
            txt += f" Invulnerável: {p.invulnerable}\n"
            txt += f" Inventory ({len(p.inventory)}): {[b.name for b in p.inventory]}\n"
            self._update_info_text(txt)

        def _show_brainrot_info(self, b: Brainrot):
            txt = f"Brainrot: {b.name}\n"
            txt += f" ID: {b.id}\n"
            txt += f" Pos: {b.pos}\n"
            txt += f" Value: {b.value}\n"
            txt += f" Owner: {b.picked_by or 'livre'}\n"
            self._update_info_text(txt)

        def _show_distances(self):
            p = self._get_selected_player()
            if not p:
                messagebox.showinfo("Seleção", "Selecione um jogador primeiro.")
                return
            lines = [f"Distâncias a partir de {p.name}:"]
            for other in self.players:
                if other.name == p.name:
                    continue
                lines.append(f" - até {other.name}: {dist(p.pos, other.pos):.2f} unidades (pos {other.pos})")
            self._update_info_text("\n".join(lines))

        def _update_info_text(self, content: str):
            self.info_text.configure(state="normal")
            self.info_text.delete("1.0", "end")
            self.info_text.insert("end", content)
            self.info_text.configure(state="disabled")

    app = HogBluePanel()
    app.mainloop()

# -------------------------
# Entrada principal
# -------------------------
def main():
    parser = argparse.ArgumentParser(description="hog blue - simulação unificada (GUI/CLI)")
    parser.add_argument("--cli", action="store_true", help="Executa em modo console (CLI)")
    args = parser.parse_args()
    if args.cli:
        cli_menu()
    else:
        run_gui()

if __name__ == "__main__":
    main()
