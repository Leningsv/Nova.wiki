Validacion Directorio


        private void ValidateDirectory()
        {
            try
            {
                //Verifica la Existencia del Directorio
                if (Directory.Exists(ConfigurationManager.AppSettings["PathPhotoVisitor"]))
                {
                    Console.WriteLine("That path exists already.");
                }
                else
                {
                    DirectoryInfo di = Directory.CreateDirectory(ConfigurationManager.AppSettings["PathPhotoVisitor"]);
                }
            }
            catch(Exception ex)
            {
                throw;
            }            
        }

### Lectura Documento DOC o DOCX y remplazo de campos

        /// <summary>
        /// Librerias Nesesarias
        /// using DocumentFormat.OpenXml.Packaging;
        /// using DocumentFormat.OpenXml.Wordprocessing;
        /// </summary>
        /// <param name="fullPathTempFile"></param>
        /// <param name="listKeyWord"></param>
        /// <returns></returns>
        public bool ProcessFile(string fullPathTempFile, List<string> listKeyWord)
        {
            bool res = false;
            try
            {
                using (WordprocessingDocument doc = WordprocessingDocument.Open(String.Format("C:/Users/lsamaniego/Documents/Ejemplo Plantilla.docx"), true))
                {
                    var body = doc.MainDocumentPart.Document.Body;
                    foreach (var textItem in body.Descendants<Text>().Where(textItem => textItem.Text.Contains("«afCiudad»")))
                    {
                        textItem.Text = textItem.Text.Replace("«afCiudad»", "Quito");
                    }
                }
            }
            catch (Exception ex)
            {

                throw;
            }
            return res;
        }