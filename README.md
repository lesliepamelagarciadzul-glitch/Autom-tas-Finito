# Definición del AFD 2: Acepta cadenas que contienen la subcadena "10"
dfa2 = DFA(
    # Q: Conjunto de estados
    states={'q0', 'q1', 'q2', 'q3'},
    # Σ: Alfabeto
    input_symbols={'0', '1'},
    # δ: Función de transición (del diagrama)
    transitions={
        'q0': {'1': 'q1', '0': 'q0'}, # q0: Nada o solo 0s vistos
        'q1': {'0': 'q2', '1': 'q1'}, # q1: Visto un 1, esperando un 0
        'q2': {'0': 'q2', '1': 'q3'}, # q2: Visto "10" (final)
        'q3': {'0': 'q2', '1': 'q3'}  # q3: Se vio un 1 después de q2. El 0 lleva de nuevo a q2 (otra subcadena 10)
    },
    # q0: Estado inicial
    initial_state='q0',
    # F: Conjunto de estados de aceptación
    final_states={'q2'}
)

# Cadenas para probar
cadenas_validas_2 = ['10', '010', '1101', '00100', '1010']
cadenas_invalidas_2 = ['', '0', '1', '0000', '11111'] # No contienen "10"

print("\n--- AFD 2: Contiene la subcadena '10' ---")
print("\n--- Cadenas Válidas ---")
for cadena in cadenas_validas_2:
    aceptada = dfa2.accepts_input(cadena)
    print(f"Cadena '{cadena}': {'Aceptada' if aceptada else 'Rechazada'}")

print("\n--- Cadenas Inválidas ---")
for cadena in cadenas_invalidas_2:
    aceptada = dfa2.accepts_input(cadena)
    print(f"Cadena '{cadena}': {'Aceptada' if aceptada else 'Rechazada'}")
