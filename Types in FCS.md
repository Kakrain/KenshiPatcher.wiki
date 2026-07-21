## Types in FCS

On this page, we will cover the different field types used in records.

<p align="center">
  <img src="images/FCS8.png" height="350">
</p>

Although FCS displays many different field types, internally they are all represented by a small set of primitive types:

- `Bool`
- `Float`
- `Long`
- `Vec3`
- `Vec4`
- `String`
- `Filename`

In addition to these field types, a record can reference other records through the panel on the right.

There are two kinds of record references:

- **Extra Data**
- **Instances**