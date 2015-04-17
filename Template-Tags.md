[DRAFT — This page is a work in progress]

There are two parts to each template: Table-Level and Field-Level.  The tags available to the Table-level are present within the field-level, and not the other way around within XML (*.xtpl)

The most important construct of this tool is the TableTemplate semantic which allows for `transclusion` of other templates as applied to your defined data-schematic.

## TableTemplate tag

    $(TableTemplate,my.template.name[, FixedTable|$(TableName)][, TableName])

- Parameters
    - (1) Template-Name
    - (2) (optional) Table-Name
    - Any number of tables may be specified, or (rather) by supplying the `$(TableName)` tag rather then a fixed name such as `"my-tablename"`, you can enable the template to support multiple assertions.
    - as a rule of thumb, you should not use spaces or non-ascii characters within data-table or data-table-field names (of course).

The following example has the first parameter specifying the template being used.  Each tag following specifies the table being applied to the template.

```csharp
    $(TableTemplate: myTemplate, table1, table2, table3)
```

When the above template syntax is used, it may be applied to a template such as the one below:

```csharp
    // why doesn't this make any sense?
    // please ignore this.  I think I should have put a actual template here.
    $(TableTemplate: $(TableName))
```

When the template (output) is being generated, a database-name becomes the current context, and is applied to a given template:

    // this is another unwritten template (please ignore it)
    $(TableTemplate)

> Apologies for the shoddy templates up there, there are working configuration files in the project directory [`/gen/Schematics`](https://github.com/tfwio/cor3-gen/tree/master/source/gen/Schematics).

## Global Tags

<table>
<thead>
<tr>
<th>tag</th>
<th>descriptor</th>
<th>description</th>
</tr>
</thead>
<tbody>
<tr>
<td>Date</td>
<td>Current DateTime</td>
<td>Provides the date in a short format: {yy/MM/dd}</td>
</tr>
<tr>
<td>Time</td>
<td>Current DateTime</td>
<td>Provides time in a short format: {hh:mm tt}</td>
</tr>
<tr>
<td>DateTime</td>
<td>Current DateTime</td>
<td>Provides the full DateTime in the format: {yy/MM/dd hh:mm tt} or maybe {yyMMdd-hhmmss}</td>
</tr>
</tbody>
</table>

## Table-Level Tags

All tags are defined in [TableElement.cs](https://github.com/tfwio/cor3-gen/blob/master/source/GenaratorLib/Source/Elements/TableElement.cs#L468-L574).
All tags are enclosed in the same tag-syntax as the others `$([tagname])`.

## Field-Level Tags

Most of these tags are on the design view within the application with an exception to the alternative representations of case, and the 'clean' versions of some of the data-field or data-table names.  There are a few simple transformations made by way of using such as the alternative tags.

A **friendly** version of a name might be applied to a table-name, field-name or alias.  Quite simply, we call a string extension method from [cor3.data/blob/master/Extensions/System.FieldStringExtension.cs](https://github.com/tfwio/cor3.data/blob/master/Extensions/System.FieldStringExtension.cs#L174) is called.

Currently, documentation on this needs work and the general semantics are defined and un-documented formally, until its gotten to...

[Here](https://github.com/tfwio/cor3-gen/wiki/TemplateTags:-old-mediawiki-docs;-possibly-obsolete) is another version of this particular table (from an old local mediawiki post).

<table>
<tr>
<th>Tag</th>
<th>Source Element</th>
<th>Detail</th>
<th>Transformation</th>
</tr>
<tr>
<td>DataName</td>
<td>User Provided</td>
<td>Corresponds to the database->table->field entity. This is required.</td>
<td></td>
</tr>
<tr>
<td>DataNameQ</td>
<td>...</td>
<td>Same as DataName, however converts value 'id', 'Id' or 'ID' to 'xid'.  
This is particularly useful for scenarios where 'id' (keyword) is reserved for other uses and the field-name might conflict---so we would know to rather use 'xid'.</td>
<td></td>
</tr>
<tr>
<td>dataname</td>
<td>DataName</td>
<td>A lowercase version of `DataName`</td>
</tr>
<tr>
<td>DataNameC</td>
<td></td>
<td></td>
</tr>
<tr>
<td>CleanName,Nodash</td>
<td></td>
<td></td>
</tr>
<tr>
<td>FriendlyName</td>
<td></td>
<td></td>
</tr>
<tr>
<td>CleanName</td>
<td></td>
<td></td>
</tr>
<tr>
<td>FriendlyNameC </td>
<td></td>
<td>Same as `FriendlyName`, Capitalized</td>
</tr>
<tr>
<td>DataAlias</td>
<td></td>
<td></td>
</tr>
<tr>
<td>dataalias</td>
<td></td>
<td></td>
</tr>
<tr>
<td>DataAliasC</td>
<td></td>
<td></td>
</tr>
<tr>
<td>CleanAlias,Nodash</td>
<td></td>
<td></td>
</tr>
<tr>
<td>FriendlyAlias</td>
<td></td>
<td></td>
</tr>
<tr>
<td>CleanAlias</td>
<td></td>
<td></td>
</tr>
<tr>
<td>FriendlyAlias</td>
<td></td>
<td></td>
</tr>
<tr>
<td>DataType</td>
<td></td>
<td></td>
</tr>
<tr>
<td>datatype</td>
<td></td>
<td></td>
</tr>
<tr>
<td>DataTypeNative</td>
<td></td>
<td></td>
</tr>
<tr>
<td>DataTypeNativeF</td>
<td></td>
<td></td>
</tr>
<tr>
<td>datatypenative</td>
<td></td>
<td></td>
</tr>
<tr>
<td>FlashDataType</td>
<td>?</td>
<td></td>
</tr>
<tr>
<td>FormatString</td>
<td></td>
<td></td>
</tr>
<tr>
<td>MaxLMAX</td>
<td></td>
<td></td>
</tr>
<tr>
<td>nmax</td>
<td></td>
<td></td>
</tr>
<tr>
<td>smax</td>
<td></td>
<td></td>
</tr>
<tr>
<td>MaxLength</td>
<td></td>
<td></td>
</tr>
<tr>
<td>CodeBlock</td>
<td></td>
<td></td>
</tr>
<tr>
<td>BlockAction</td>
<td></td>
<td></td>
</tr>
<tr>
<td>FormType</td>
<td></td>
<td></td>
</tr>
<tr>
<td>FormTypeClean</td>
<td></td>
<td></td>
</tr>
<tr>
<td>formtype</td>
<td></td>
<td></td>
</tr>
<tr>
<td>IsString</td>
<td></td>
<td></td>
</tr>
<tr>
<td>IsBool</td>
<td></td>
<td></td>
</tr>
<tr>
<td>IsNum</td>
<td></td>
<td></td>
</tr>
<tr>
<td>Native</td>
<td></td>
<td></td>
</tr>
<tr>
<td>NativeNullType</td>
<td></td>
<td></td>
</tr>
<tr>
<td>NativeNullValue</td>
<td></td>
<td></td>
</tr>
<tr>
<td>SqlFormat</td>
<td></td>
<td></td>
</tr>
<tr>
<td>Format</td>
<td></td>
<td></td>
</tr>
<tr>
<td>fmax</td>
<td></td>
<td></td>
</tr>
<tr>
<td>max</td>
<td></td>
<td></td>
</tr>
<tr>
<td>UseFormat</td>
<td></td>
<td></td>
</tr>
<tr>
<td>IsNullable</td>
<td></td>
<td></td>
</tr>
<tr>
<td>DataTypeNullable</td>
<td></td>
<td></td>
</tr>
<tr>
<td>Description</td>
<td></td>
<td></td>
</tr>
<tr>
<td>DefaultValue</td>
<td></td>
<td></td>
</tr>
</table>

This is not a complete list of the template-tags...  Just a list of the tags that I tend to forget.

See [TemplateFactory.cs](https://github.com/tfwio/cor3-gen/blob/90c5a763a2610c8e7c46b56be52c26c683c33520/source/GenaratorLib/Source/Parser/ParserHelper.cs#L50-L53) for the source of these.

**FieldIndex** — (integer) zero-inclusive field-index value; EG: Field number.

**IsPrimary** — `true` if the field is the primary key, otherwise `false`.

**PrimaryKey** — primary-key name

----

The rest of the tags can be found in [FieldElement.cs](https://github.com/tfwio/cor3-gen/blob/master/source/GenaratorLib/Source/Elements/FieldElement.cs#L196-L396)#L196-L396