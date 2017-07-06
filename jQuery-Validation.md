### Adicion Atributos para Validar

Para este trabajo se utlizara la libreria de jquery **jQuery.validator.** Seguido de esto se crea un atributo al cual se le agrega una validacion customizada.

    jQuery.validator.addMethod("domain", function (value, element) {
        var flag = false;
        listaCatalogo.forEach(function (catalogo) {
            if (value.indexOf(catalogo.CTG_VALOR) === 0) {
                flag = true;
            }
        });
        if (flag) {
            return this.optional(element) || value;
        }
    }, 'Número o tipo de tarjeta no válido.');
    $('#txtNumeroTarjeta').attr({
        'domain': true,
        'required': true,
    });

### Adición validaciones Elemento JQuery

    var $txtDecimal = $('#txtDecimal');
    $txtDecimal.attr({
        'required': true,
        'placeholder': 'Mensaje..',
        'min': 0,
        'max': 99,                
        'class': 'form-control'
    });
 
### Validación Solo Numeros Enteros

Con Step se determina el valor multiplo de la validacion. Para el caso de enteros lo ideal es el 1.

    var $txtCotizacion = $('#txtCotizacion');
    $txtCotizacion.attr({
        'step': '1',
    });

### Eliminar validaciones Elemento JQuery

    var $txtDecimal = $('#txtDecimal');
    $txtDecimal.removeAttr('required');

### URLs

Validaciones JQuery: https://jqueryvalidation.org/

Validacion Colores JQuery: https://stackoverflow.com/questions/6168926/jquery-validation-how-to-make-fields-red

Cambio Mensages por Defecto JQueryValidator: http://codig0x22.blogspot.com/2013/09/traducir-mensajes-por-defecto-de-jquery-validator-espanol.html

Adicion Atributos (Validacion): https://jqueryvalidation.org/jQuery.validator.addMethod/
