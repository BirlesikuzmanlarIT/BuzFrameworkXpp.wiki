```C#
static TransDate getDateFromDialog(
            boolean _throwErrorIfEmpty = false,
            Description     _caption = "",
            Description255  _helpText1 = "",
            Description255  _helpText2 = "",
            Description255  _helpText3 = "",
            TransDate       _defaultTransDate = dateNull())
    {
        Dialog dialog;
        DialogField dfTransDate;        
        
        dialog = new dialog(_caption);
        if( _helpText1 )
			dialog.addText(_helpText1);
        if( _helpText2 )
            dialog.addText(_helpText2);
        if( _helpText3 )
            dialog.addText(_helpText3);
        
        dfTransDate = dialog.addFieldValue(extendedTypeStr(TransDate), _defaultTransDate);
        if( !dialog.run() )
            return dateNull();
        
        if( _throwErrorIfEmpty && !dfTransDate.value() )
            throw error("Tarih boş bırakılamaz");
        
        return dfTransDate.value();        
    }
```