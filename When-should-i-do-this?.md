# When should i use MondotBeautify?
Normally concatenating is more than enough to use the codes together, but for better readability MondotBeautify is used for any code that will appear for the user.  

In this example, a signal is emitted to show the user the code:  
```gdscript
func move_collection(src_uri, src_db, src_col, dest_uri, dest_db):
	var code = MondotBeautifier.beautify_code([
		ImportCode.import_mongoclient(),
		CollectionCode.move_collection(src_col, dest_uri, dest_db, src_col)
	])
	
	emit_signal("shell_requested", src_uri, src_db, code)
```

In case you just want to run the code, this is more than enough:  
```gdscript
func move_collection(src_uri, src_db, src_col, dest_uri, dest_db):
	var code = (
        	ImportCode.import_mongoclient() +
		CollectionCode.move_collection(src_col, dest_uri, dest_db, src_col)
	)

	$PythonWatcher.run(code, src_uri, src_db)
```

The code can be concatenated because every piece of code starts with a `\n` and ends with `\n`.  