Info on how to create custom unity editors to speed up your workflows.

Creating a List in a custom UI window
```
private void CreateListUI(string property)
    {
        //to show the list of tiles//
        ScriptableObject target = this;
        SerializedObject so = new SerializedObject(target);
        SerializedProperty stringsProperty = so.FindProperty(property);
        EditorGUILayout.PropertyField(stringsProperty, true);
        so.ApplyModifiedProperties();
        //end for the list of tiles
    }
```