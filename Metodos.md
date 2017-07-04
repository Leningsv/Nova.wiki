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