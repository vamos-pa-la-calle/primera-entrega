from abc import ABC, abstractmethod

# Clase abstracta
class Animal(ABC):

    @abstractmethod
    def hacer_sonido(self):
        pass


# Mixins
class CaminarMixin:
    def caminar(self):
        print("Estoy caminando")


class NadarMixin:
    def nadar(self):
        print("Estoy nadando")


class VolarMixin:
    def volar(self):
        print("Estoy volando")


# Clases que usan los mixins
class Perro(Animal, CaminarMixin):

    def hacer_sonido(self):
        print("El perro ladra")


class Pato(Animal, CaminarMixin, NadarMixin, VolarMixin):

    def hacer_sonido(self):
        print("El pato hace cuac")


class Tiburon(Animal, NadarMixin):

    def hacer_sonido(self):
        print("El tiburón no hace sonido")


# Pruebas
def main():
    perro = Perro()
    perro.hacer_sonido()
    perro.caminar()

    print("-----------")

    pato = Pato()
    pato.hacer_sonido()
    pato.caminar()
    pato.nadar()
    pato.volar()

    print("-----------")

    tiburon = Tiburon()
    tiburon.hacer_sonido()
    tiburon.nadar()


if __name__ == "__main__":
    main()
