# What is a YAML?

- Ain't Markup Language
- A strict superset of JSON
- A human-friendly data serialization language for all programming languages.
- A YAML file relies on whitespace and indentation to indicate nesting.
- The number of spaces used for indentation doesn’t matter as long as they are consistent.
- Tab characters cannot be used for indentation in YAML files; only spaces can be used.

## Basic YAML syntax

A YAML format primarily uses three node types:
1. Maps/Dictionaries (YAML calls it mapping)  
   - The content of a mapping node is an unordered set of key/value node pairs, with the restriction that each of the keys is unique. YAML places no further restrictions on the nodes.   
   - Maps in YAML files can be nested by increasing the indentation, or new maps can be created at the same level by resolving the previous one.
2. Arrays/Lists (YAML calls them sequences)  
    - The content of a sequence node is an ordered series of zero or more nodes. In particular, a sequence may contain the same node more than once. It could even contain itself.
    - Sequences in YAML are represented by using the hyphen (-) and space.  
    - Can be embedded inside a map using indentation.
3. Literals (Strings, numbers, boolean, etc.)  
    - The content of a scalar node is an opaque datum that can be presented as a series of zero or more Unicode characters.

![image](https://github.com/user-attachments/assets/df76100b-3343-412b-9ce2-bd6f9187a428)

![image](https://github.com/user-attachments/assets/39730f59-1cce-44fc-8634-a0e4f399825c)

![image](https://github.com/user-attachments/assets/78d118cf-0dfb-4578-9c2e-a6712b7b61e3)

![image](https://github.com/user-attachments/assets/b7807ab2-c752-47f0-aaec-812f3fe35762)


![image](https://github.com/user-attachments/assets/f492ac82-4169-4576-9d6a-9265945f21bf)

![image](https://github.com/user-attachments/assets/5c9841ec-9622-4618-b674-352a278a0a58)

![image](https://github.com/user-attachments/assets/506a8977-3553-4fed-8c67-a1effd29943d)

![image](https://github.com/user-attachments/assets/4c729bc6-7727-471f-b635-566e5e17dfd7)

# Normalized YAML

The YAML specification supports a number of features that you should probably never use, things that will not universally work across all parsers, will make your YAML non-portable to JSON, and will likely confuse people unfamiliar with these functions:
- Anchors
- References
- Extensions

![image](https://github.com/user-attachments/assets/9f7b9035-314c-43e8-b965-06d0ea51fad7)

Using new YAML data types will not necessarily directly transfer to JSON parsers, including:
- date/datetime
- set
- !!binary

https://spacelift.io/blog/yaml