# What is a YAML?

- Ain't Markup Language
- A strict superset of JSON
- A human-friendly data serialization language for all programming languages.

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