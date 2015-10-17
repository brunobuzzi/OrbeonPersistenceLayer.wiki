It is possible to migrate all forms stored in MySql to GemStone/S in this section the migration process is described. <br>
To migrate an application named 'myApp' and the form defitition named 'myFirstForm' execute the following:
```smalltalk
(OrbeonMySQLMigrator forApplicationNamed: 'myApp') migrateFormDefinitionNamed: 'myFirstForm'.
```