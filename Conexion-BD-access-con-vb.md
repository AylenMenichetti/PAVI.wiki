Dim conexion As New Data.OleDB.oleDBConnection 
Dim comando As New Data.OleDB.oleDBcommand 
Dim tabla As New Data.datatable

conexion.connectionString = Me.CadenaDeConexion 'tu direccion a la BD 
conexion.open ()

cmd.connection = conexion 
cmd.commandType = CommandType.Text 
cmd.CommandText = Me.consultaSQL

tabla.load (cmd.ExecuteReader ()) 'para cargar la tabla leyendo ONU de la estafa seleccione 
cmd.executeNonQuery 'Comandos párr SQL eliminar, actualizar o Introduzca 
conexion.close ()

return tabla 'si es Necesario