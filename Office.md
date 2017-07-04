# Contenido

1. Validacion y Creacion de directorios
1. Interaccion Archivos

## Requisistos

Para el uso de los metodos, utilizare dos clases. No es nesesario el uso de las mismas.

**AuxFile** Almacena la Estructura de un Archivo

    public class AuxFile
    {
        public string Name { get; set; }
        public string Extention { get; set; }
        public string Base64 { get; set; }
        public string FullTempPath { get; set; }
    }

**KeyWordFile** Almacena la Estructura de una palabra clave

    public class KeyWordFile
    {
        public string Code { get; set; }
        public string Value { get; set; }
    }

### Interaccion Archivos

Lectura Archivo C#

### Validacion y Creacion de directorios

El siguiente metodo valida la Existencia de un directorio, en caso de no existir procede a crearlo.

        private void ValidateDirectory(string directory)
        {
            try
            {
                //Verifica la Existencia del Directorio
                if (Directory.Exists(directory))
                {
                    Console.WriteLine("That path exists already.");
                }
                else
                {
                    DirectoryInfo di = Directory.CreateDirectory(directory);
                }
            }
            catch (Exception ex)
            {
                throw;
            }
        }

### Interaccion Archivos

**Lectura de Archivos**

        byte[] bytes = File.ReadAllBytes("C:/Users/lsamaniego/Documents/EjemploPlantilla.docx");
        string file64 = Convert.ToBase64String(bytes);

Escritura Archivos o Creacion

        private bool GenerateTempFile(AuxFile auxFile)
        {
            bool res = false;
            try
            {
                Byte[] bytes = Convert.FromBase64String(auxFile.Base64);
                File.WriteAllBytes(auxFile.FullTempPath, bytes);
                res = true;
            }
            catch (Exception ex)
            {
                throw;
            }
            return res;
        }
   
# Bibliografia

### URLs

**Interaccion con Doc y Docx **

**Proyecto (OpenSource):** https://github.com/OfficeDev/Open-XML-SDK

**Documentacion:** https://msdn.microsoft.com/en-us/library/office/bb491088.aspx

