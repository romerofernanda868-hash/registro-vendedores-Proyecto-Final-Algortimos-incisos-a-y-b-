# registro-vendedores-Proyecto-Final-Algortimos-incisos-a-y-b-
Proyecto final de Algoritmos incisos A y B
# ------------------ Clase (Registro) ------------------

class Equipo:
    """Representa un equipo de cómputo en el inventario."""
    def __init__(self, id_activo, tipo, marca, modelo, procesador, ram, almacenamiento, precio):
        self.id_activo = id_activo
        self.tipo = tipo  # Ej: Laptop, Desktop, Servidor
        self.marca = marca
        self.modelo = modelo
        self.procesador = procesador
        self.ram = ram
        self.almacenamiento = almacenamiento
        self.precio = precio
        self.estado = "Disponible" # Estado inicial

    def __str__(self):
        """Método para representar el objeto Equipo como cadena."""
        return (f"**ID Activo:** {self.id_activo}\n"
                f"  Tipo: {self.tipo} | Marca: {self.marca} | Modelo: {self.modelo}\n"
                f"  **Especificaciones:**\n"
                f"    CPU: {self.procesador}\n"
                f"    RAM: {self.ram}\n"
                f"    Almacenamiento: {self.almacenamiento}\n"
                f"  Precio: ${self.precio:,.2f}\n"
                f"  Estado: **{self.estado}**")

# Lista global para almacenar todos los objetos Equipo (El Inventario principal)
INVENTARIO_EQUIPOS = []

# ------------------ Funciones del Sistema ------------------

def registrar_n_equipos():
    """Permite registrar 'N' equipos en el inventario."""
    while True:
        try:
            n = int(input("¿Cuántos equipos de cómputo desea registrar? (Ingrese 0 para salir): "))
            if n < 0:
                print("Por favor, ingrese un número no negativo.")
                continue
            break
        except ValueError:
            print("Entrada no válida. Por favor, ingrese un número.")

    for i in range(n):
        print(f"\n--- REGISTRANDO EQUIPO {i + 1} DE {n} ---")
        
        # Validación de ID de Activo
        while True:
            id_activo = input("ID de Activo Único (Ej: EQ-001): ").strip().upper()
            if any(eq.id_activo == id_activo for eq in INVENTARIO_EQUIPOS):
                print("⚠️ Este ID de Activo ya está registrado. Ingrese uno diferente.")
            else:
                break

        tipo = input("Tipo de Equipo (Laptop/Desktop/Servidor): ")
        marca = input("Marca: ")
        modelo = input("Modelo: ")
        procesador = input("Procesador (Ej: Core i7, Ryzen 5): ")
        ram = input("RAM (Ej: 16GB): ")
        almacenamiento = input("Almacenamiento (Ej: 512GB SSD): ")

        while True:
            try:
                precio = float(input("Precio de Compra/Costo: Q"))
                if precio < 0:
                    print("El precio no puede ser negativo.")
                    continue
                break
            except ValueError:
                print("Entrada no válida. Ingrese un número para el precio.")

        nuevo_equipo = Equipo(id_activo, tipo, marca, modelo, procesador, ram, almacenamiento, precio)
        INVENTARIO_EQUIPOS.append(nuevo_equipo)
    
    if n > 0:
        print(f"\n✅ Se han registrado exitosamente {n} equipos en el inventario.")


def mostrar_inventario_completo():
    """Muestra todos los equipos con todos sus datos."""
    if not INVENTARIO_EQUIPOS:
        print("\n⚠️ El inventario de equipos está vacío. Por favor, registre equipos primero.")
        return

    print("\n=========================================================")
    print("           INVENTARIO COMPLETO DE EQUIPOS DE CÓMPUTO")
    print("=========================================================")
    
    for i, equipo in enumerate(INVENTARIO_EQUIPOS):
        print(f"\n--- EQUIPO #{i + 1} ---")
        # El método __str__ se encarga de formatear la salida
        print(equipo)
        print("---------------------------------------------------------")


def menu_principal():
    """Función principal que maneja el menú del sistema."""
    while True:
        print("\n=== SISTEMA DE INVENTARIO DE CÓMPUTO ===")
        print("1. Registrar 'N' equipos")
        print("2. Mostrar inventario completo")
        print("3. Salir")
        print("-----------------------------------------")
        
        opcion = input("Seleccione una opción: ")

        if opcion == '1':
            registrar_n_equipos()
        elif opcion == '2':
            mostrar_inventario_completo()
        elif opcion == '3':
            print("Saliendo del sistema. ¡Inventario cerrado!")
            break
        else:
            print("Opción no válida. Por favor, intente de nuevo.")

# Ejecución del programa
if __name__ == "__main__":
    menu_principal()
