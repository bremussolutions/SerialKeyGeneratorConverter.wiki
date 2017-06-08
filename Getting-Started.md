To convert a registration file which was generated with the Serial Key Generator in a .NET Core compatible format, follow the following steps:

## Installation

1. Download the [current version](https://github.com/bremussolutions/SerialKeyGeneratorConverter/releases) of the Serial Key Generator Converter
2. Unzip the installation files and install the application

## Registration File (Serial Key Generator 7.0)

1. Open the Serial Key Generator 7.0
2. Generate some serials:

![Generate Serials](https://github.com/bremussolutions/SerialKeyGeneratorConverter/blob/master/Documentation/Images/getting_started_01.JPG)

3. Click on _Registration File_ > _Generate new..._ and save the new registration file:

![New Registration File](https://github.com/bremussolutions/SerialKeyGeneratorConverter/blob/master/Documentation/Images/getting_started_02.JPG)

4. After the registration file was created the Source code generator opens. Choose C# .NET and then click OK to generate the validation source code:

![New Registration File](https://github.com/bremussolutions/SerialKeyGeneratorConverter/blob/master/Documentation/Images/getting_started_03.JPG)

5. Take the generated source code and modify the `ValidateSerialKey` method:

		public int ValidateSerialKey(string file, string fileChecksum, string serial)
        {
            string serialHash = string.Empty;

            // File not exists
            if (File.Exists(file) != true) return -1;

            // File not valif (checksum)
            if (SHA256File(file) != fileChecksum) return -2;

            try
            {
                using (var connection = new SqliteConnection($"Data Source={file}"))
                {
                    connection.Open();
                    var command = new SqliteCommand("SELECT * FROM Hash WHERE SerialHash ='" + SHA512String(serial) + "'", connection);
                    var reader = command.ExecuteReader();

                    while (reader.Read())
                    {
                        serialHash = reader.ToString();
                    }
                }

                if (string.IsNullOrEmpty(serialHash))
                {
                    return -3;
                }
                else
                {
                    return 0;
                }
            }
            catch (Exception ex)
            {
                return -4;
            }
        }

## Convertion (Serial Key Generator Converter)

1. Start the Serial Key Generator Converter
2. Open a registration file with _File_ -> _Open..._

![New Registration File](https://github.com/bremussolutions/SerialKeyGeneratorConverter/blob/master/Documentation/Images/getting_started_04.JPG)

3. To convert the registration file click on _Convert_ -> _Start Convertion..._ and choose a name of the new registration file.

4. After the convertion you can pick the checksum of the new registration file

![New Registration File](https://github.com/bremussolutions/SerialKeyGeneratorConverter/blob/master/Documentation/Images/getting_started_05.JPG)