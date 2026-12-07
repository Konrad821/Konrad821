import random
import matplotlib.pyplot as plt
import numpy as np
import streamlit as st

# Ustawienia strony (musi być jako pierwsza komenda Streamlit)
st.set_page_config(
    page_title="Święty Mikołaj",
    page_icon="🎅",
    layout="centered"
)

# Tytuł aplikacji
st.title("🎅 Wesołych Świąt!")
st.write("Witaj w mojej świątecznej aplikacji!")
st.write("Poznaj Świętego Mikołaja i stwórz własną zimową atmosferę.")

# INTERAKTYWNOŚĆ - wybór liczby śnieżynek
st.subheader("❄️ Ustawienia śniegu")

liczba_sniezynek = st.slider(
    "Wybierz liczbę płatków śniegu:",
    min_value=0,
    max_value=200,
    value=80
)

# Najpierw inicjalizujemy ziarno w pamięci sesji, potem obsługujemy przycisk
if "ziarno" not in st.session_state:
    st.session_state["ziarno"] = 42

if st.button("❄️ Zmień układ śniegu"):
    st.session_state["ziarno"] = random.randint(1, 10000)


def narysuj_kolo(ax, x, y, promien, kolor, zorder=4):
    """
    Funkcja pomocnicza do rysowania kół.
    Wykorzystuje bibliotekę matplotlib.
    """
    kolo = plt.Circle(
        (x, y),
        promien,
        color=kolor,
        zorder=zorder
    )
    ax.add_patch(kolo)


# 1. Inicjalizacja wykresu i świątecznego tła
fig, ax = plt.subplots(figsize=(8, 10))
fig.patch.set_facecolor('#0d1b2a')
ax.set_facecolor('#0d1b2a')

# Ustawienie limitów osi
ax.set_xlim(0, 100)
ax.set_ylim(0, 120)
ax.set_aspect('equal')

ax.set_title(
    "Wesołych Świąt! - Święty Mikołaj",
    fontsize=16,
    color='white',
    weight='bold',
    pad=15
)

# 2. Generowanie płatków śniegu
random.seed(st.session_state["ziarno"])

for _ in range(liczba_sniezynek):
    x_snieg = random.uniform(0, 100)
    y_snieg = random.uniform(0, 120)

    # Instrukcja warunkowa if
    if y_snieg > 80:
        rozmiar = random.uniform(3, 6)
    else:
        rozmiar = random.uniform(1, 3)

    ax.scatter(
        x_snieg,
        y_snieg,
        color='white',
        s=rozmiar,
        alpha=0.8,
        zorder=1
    )

# 3. Czerwony płaszcz (bez polskich znaków w nazwach zmiennych)
x_plaszcz = [20, 80, 70, 30]
y_plaszcz = [10, 10, 50, 50]

plaszcz = plt.Polygon(
    np.column_stack((x_plaszcz, y_plaszcz)),
    color='#c1121f',
    zorder=2
)
ax.add_patch(plaszcz)

# Białe futerko na dole płaszcza
futerko_dol = plt.Rectangle(
    (20, 10), 60, 5,
    color='#fdf0d5',
    zorder=3
)
ax.add_patch(futerko_dol)

# Biały pas pionowy
pas_pionowy = plt.Rectangle(
    (47, 15), 6, 35,
    color='#fdf0d5',
    zorder=3
)
ax.add_patch(pas_pionowy)

# Czarny pas poziomy
pas_czarny = plt.Rectangle(
    (27, 25), 46, 6,
    color='black',
    zorder=3
)
ax.add_patch(pas_czarny)

# Złota klamra
klamra = plt.Rectangle(
    (44, 23), 12, 10,
    edgecolor='#fbc02d',
    facecolor='none',
    linewidth=3,
    zorder=4
)
ax.add_patch(klamra)

# 4. Drewniana laska Mikołaja
laska_trzon = plt.Rectangle(
    (75, 10), 4, 75,
    color='#8b5a2b',
    zorder=3
)
ax.add_patch(laska_trzon)

# Zakrzywienie laski
theta = np.linspace(0, np.pi, 50)
x_luk = 73 + 4 * np.cos(theta)
y_luk = 85 + 4 * np.sin(theta)

ax.plot(
    x_luk,
    y_luk,
    color='#8b5a2b',
    linewidth=8,
    solid_capstyle='round',
    zorder=3
)

# Rękaw i rękawiczka
rekaw = plt.Polygon(
    np.column_stack(([58, 77, 75, 58], [38, 43, 48, 43])),
    color='#c1121f',
    zorder=3
)
ax.add_patch(rekaw)

narysuj_kolo(ax, 76, 45, 3.5, '#fdf0d5')

# 5. Twarz Mikołaja
twarz = plt.Rectangle(
    (38, 55), 24, 20,
    color='#ffdbac',
    zorder=3
)
ax.add_patch(twarz)

# Oczy
narysuj_kolo(ax, 45, 67, 1.5, 'black')
narysuj_kolo(ax, 55, 67, 1.5, 'black')

# Nos
narysuj_kolo(ax, 50, 63, 2, '#e07a5f')

# 6. Broda Mikołaja
dla_brody_x = [
    38, 41, 44, 47, 50, 53, 56, 59, 62,
    41, 44, 47, 50, 53, 56, 59,
    44, 47, 50, 53, 56,
    47, 50, 53, 50
]

dla_brody_y = [
    55, 53, 51, 50, 49, 50, 51, 53, 55,
    47, 45, 44, 43, 44, 45, 47,
    41, 39, 38, 39, 41,
    35, 33, 35, 30
]

for bx, by in zip(dla_brody_x, dla_brody_y):
    narysuj_kolo(ax, bx, by, 4, '#fdf0d5')

# 7. Czapka świąteczna
x_czapka = [36, 64, 50]
y_czapka = [75, 75, 100]

czapka = plt.Polygon(
    np.column_stack((x_czapka, y_czapka)),
    color='#c1121f',
    zorder=4
)
ax.add_patch(czapka)

# Biały pompon
narysuj_kolo(ax, 50, 100, 3.5, '#fdf0d5', zorder=5)

# Białe futerko czapki
futerko_czapki = plt.Rectangle(
    (35, 72), 30, 5,
    color='#fdf0d5',
    zorder=5
)
ax.add_patch(futerko_czapki)

# Ukrycie osi współrzędnych
ax.axis('off')

# Wyświetlenie rysunku w Streamlit
st.pyplot(fig, use_container_width=True)

plt.close(fig)

# Informacja na dole aplikacji
st.success("🎄 Mikołaj jest gotowy! Wesołych Świąt!")
st.caption("Projekt wykonany w Pythonie z wykorzystaniem Matplotlib i Streamlit.")
