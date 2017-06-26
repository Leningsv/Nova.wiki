### Trabajo JQuery

Para trabajar con el selector desde JQUERY hay queidentificarlo a travez de el id que este use en el documento HTML. Seguido de esto la interaccion se la realizara en el interior del documento.

    $(document).ready(function () {
        //Funciones, metodos , Interaccion
    }

### Adición Elementos (Jquery)
    var listCar=[
        {
            id:1,
            name:'Auto'
        },{
            id:2,
            name:'Bus'
        },{
            id:3,
            name:'Camioneta'
        }
    ];
    var selectCar= $('#selectCar');
    $.each(listCar,function() 
    {
        selectCar.append($("<option />").val(this.id).text(this.name));
    });
    selectCar.selectpicker('refresh');

### Vaciar Select Jquery

    var selectCar= $('#selectCar');
    $('#btnCleanSelect').click(function() {
        selectCar.empty();
        selectCar.selectpicker('refresh');
    });

### Resetear Select

    selectCar.val('default');
    selectCar.selectpicker('refresh');
 
### # URLs

Documentación: https://silviomoreto.github.io/bootstrap-select/

Ejemplos: https://silviomoreto.github.io/bootstrap-select/examples/