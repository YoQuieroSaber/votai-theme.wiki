Esto sirve para borrar los taken position duplicados:

`./manage.py shell_plus`

`TakenPosition.objects.filter(person__id="omar-felix").filter(position__isnull=True).delete()`