# Doc

* Pour définir le nombre de réplicats par défaut pour les données, ajouter dans le fichier de configuration de Ceph, sous la section [global], la ligne

```
osd pool default size = 2
```