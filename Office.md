# Contenido

1. [Validacion y Creacion de directorios](Validacion y Creacion de directorios)
1. Interaccion Archivos
1. Interaccion Archivos Doc y Docx
1. Convercion de Docx a PDF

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

### Interaccion Archivos Doc y Docx

Para la interaccion de con archivos DOC y DOCX se utilizara las siguientes librerias: using DocumentFormat.OpenXml.Packaging; using DocumentFormat.OpenXml.Wordprocessing; Es muy importante acotar que cuando se para interactuar con estos se establese una conexion. Por lo cual es nesesario que no este abierto los archivos.

El siguiente metodo abre un archivo docx. E interactua con este. La funcionalidad del metodo es buscar parabras claves y remplazarlas. Como entrada tiene un listado de palabras claves las cuales son buscadas en el documento por medio de un codigo, seguido de esto son remplazadas.


        /// <summary>
        /// Librerias Nesesarias
        /// using DocumentFormat.OpenXml.Packaging;
        /// using DocumentFormat.OpenXml.Wordprocessing;
        /// </summary>
        /// <param name="fullPathTempFile">Path del directorio del documento a convertir</param>
        /// <param name="listKeyWord">Palabras claves a remplazar en el documento</param>
        /// <returns></returns>
        public bool ProcessFile(string fullPathTempFile, List<KeyWordFile> listKeyWord)
        {
            bool res = false;
            try
            {
                using (WordprocessingDocument doc = WordprocessingDocument.Open(fullPathTempFile, true))
                {
                    var body = doc.MainDocumentPart.Document.Body;
                    foreach (var item in listKeyWord)
                    {
                        foreach (var textItem in body.Descendants<Text>().Where(textItem => textItem.Text.Contains(item.Code)))
                        {
                            textItem.Text = textItem.Text.Replace(item.Code, item.Value);
                        }
                    }                   
                }
                res = true;
            }
            catch (Exception ex)
            {

                throw;
            }
            return res;
        }

**Metodo de Testeo**

        FormularyService formularyService = new FormularyService();
        [TestMethod()]
        public void ProcessFileTest()
        {
            try
            {
                var listKeyWord = new List<KeyWordFile>() {
                    new KeyWordFile()
                    {
                        Code="«afDia»",
                        Value="01"
                    },new KeyWordFile()
                    {
                        Code="«afMes»",
                        Value="Octubre"
                    },new KeyWordFile()
                    {
                        Code="«afAnio»",
                        Value="17"
                    }
                };
                formularyService.ProcessFile("C:/Users/lsamaniego/Documents/EjemploPlantilla.docx", listKeyWord);
                Assert.IsTrue(true);
            }
            catch (Exception ex)
            {
                Assert.Fail();
            }
        }
   
### Convercion de Docx a PDF

Para realizar la convercion de Archivos .docx a PPDF se utilizara la siguiente libreria **Microsoft.Office.Interop.Word**. El siguieente codigo inicialmente abre una conexcion con el archivo docx. Seguido de esto se realiza la exportacion al archivo pdf. Para esto se especifica la ruta resultante.

**Instalacion:** Buscarlo por el nuget package Manager con el siguiente nombre **Microsoft.Office.Interop.Word**

	//Generacion Archivo PDF
	Microsoft.Office.Interop.Word.Document wordDocument;
	Microsoft.Office.Interop.Word.Application appWord = new Microsoft.Office.Interop.Word.Application();
	wordDocument = appWord.Documents.Open(auxFile.FullTempPath);
	wordDocument.ExportAsFixedFormat("PathSalida/Archivo.pdf", Microsoft.Office.Interop.Word.WdExportFormat.wdExportFormatPDF);
	//Cerramos la conexion
	wordDocument.Close();

# Bibliografia

### URLs

**Interaccion con Doc y Docx**

**Proyecto (OpenSource):** https://github.com/OfficeDev/Open-XML-SDK

**Documentacion:** https://msdn.microsoft.com/en-us/library/office/bb491088.aspx

