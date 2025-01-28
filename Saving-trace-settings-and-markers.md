The trace and marker settings are saved when the programme is closed and re-opened.  No user action is necessary, it just saves the last used configuration and loads it again at startup.  The waterfall/3D time axis depth and marker peak threshold are not saved.
  
The programme saves settings in a SQLite database 'QtTSAprefs.db'.  As the programme is used, this is updated.  The database can be viewed and amended if desired using [DB Browser for SQLite ](http://sqlitebrowser.org).  **If some parts of the database are amended, QtTinySA may stop working.**
  
The default configuration database 'QtTSAprefs.db' is copied to a user configuration directory when the programme is first run.  The database in the user folder, 'QtTSAprefs.db', can be replaced if necessary, e.g. if the database is damaged.  The directory is determined by the Operating System but can be identified from the terminal logging messages, or from the Help > about menu in QtTinySA.
  
In updates of QtTinySA, the database may not be backwards-compatible.