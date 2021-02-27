Al menos uno A+ = AA* `(la ausencia de epsilón)[al menos uno, máximo inf]`
Opcional A? = A + epsilón (puede tener epsilón)
Rango [a-z] = ´a´ + ´b´ + ... + ´z´

Ej

Letra = [a-zA-Z]

dígito = ´0´,´1´,´2´,´3´,´4´,´5´,´6´,´7´,´8´,´9´

dígitos = dígito+ (dígito clausula de cleene excluyendo el epsilon)

fracción = (´.´dígitos)? `[significa que hay un carácter punto seguido de dígitos]`

### Algoritmo de Especificación léxica

Mximal Munch: cuando un token se puede asignar a dos tokenclass, se toma el más largo

Si un token no entra en una clase, se debe dar un error


***
`En el video se dan ejemplos de como formar expresiones regulares`