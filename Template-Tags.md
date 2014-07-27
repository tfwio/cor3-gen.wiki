DRAFT

There are two parts to each template: Table-Level and Field-Level.  The tags available to the Table-level are present within the field-level, and not the other way around.

The most important construct of this tool is the TableTemplate semantic which allows for `transclusion` of other templates as applied to your defined data-schematic.

## TableTemplate (tag)

    $(TableTemplate,my.template.name[, FixedTable|$(TableName)][, TableName])

- Parameters
    - (1) Template-Name
    - (2) (optional) Table-Name
    - Any number of tables may be specified, or (rather) by supplying the `$(TableName)` tag rather then a fixed name such as `"my-tablename"`, you can enable the template to support multiple assertions; for example:
    - as a rule of thumb, you should not use spaces or non-ascii characters within data-table or data-table-field names (of course).

The following example has the first parameter specifying the template being used.  Each tag following specifies the table being applied to the template.

    $(TableTemplate: myTemplate, table1, table2, table3)

When the above template syntax is used, it may be applied to a template such as the one below:
    
    $(TableTemplate: $(TableName))

When the template (output) is being generated, a database-name becomes the current context, and is applied to a given template:

    $(TableTemplate)

## Table-Level Tags

[TableElement.cs](https://github.com/tfwio/cor3-gen/blob/master/source/GenaratorLib/Source/Elements/TableElement.cs#L468-L574)

## Field-Level Tags

This is not a complete list of the template-tags...  Just a list of the tags that I tend to forget.

See [TemplateFactory.cs](https://github.com/tfwio/cor3-gen/blob/90c5a763a2610c8e7c46b56be52c26c683c33520/source/GenaratorLib/Source/Parser/ParserHelper.cs#L50-L53) for the source of these.

**FieldIndex** — (integer) zero-inclusive field-index value; EG: Field number.

**IsPrimary** — `true` if the field is the primary key, otherwise `false`.

**PrimaryKey** — primary-key name

----

The rest of the tags can be found in [FieldElement.cs](https://github.com/tfwio/cor3-gen/blob/master/source/GenaratorLib/Source/Elements/FieldElement.cs#L196-L396)#L196-L396