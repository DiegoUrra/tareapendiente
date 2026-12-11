# tareapendiente

print("Hola don Pepito")

respuesta = input()

if respuesta == "hola don jose":
    print("¿Pasó usted por mi casa?")

    respuesta = input()

    if respuesta == "por su casa yo pase":
        print("¿Vio usted a mi abuela?")

        respuesta = input()

        if respuesta == "a su abuela yo la vi":
            print("Adiós don Pepito")
            input()
            print("Adiós don José")
        else:
            print("Adiós")
    else:
        print("Adiós")
else:
    print("Adiós")