# GPA Calculator

**English** · [简体中文](README.zh-CN.md)

A small Java Swing desktop app I wrote by hand as an SFU undergrad to keep track of
my GPA. No frameworks, two source files.

## What it does

- A 40-row table for **course name, units and letter grade**.
- **Calculate** converts grades with SFU's 4.33 scale, fills each row's GPA column
  with the cumulative GPA up to that row, and shows total units plus the units
  still needed for a 120-unit degree.
- **P (pass)** grades count toward units but not toward GPA.
- **Save / Import** keeps your courses in a plain-text `.gpa` file
  (three lines per course: name, units, grade).
- Click a column header to sort.

| Grade | A+ | A | A- | B+ | B | B- | C+ | C | C- | D | F |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Points | 4.33 | 4.00 | 3.67 | 3.33 | 3.00 | 2.67 | 2.33 | 2.00 | 1.67 | 1.00 | 0 |

## Run

Requires JDK 14 or later (the code uses arrow-style `switch`).

```bash
javac -d out src/*.java
java -cp out Main
```

The project also opens directly in IntelliJ IDEA.

## Known limits

It was a quick personal tool, so it has rough edges:

- Units must be whole numbers; `1.5` throws an error.
- Grades outside the table above count as 0 points but still add units.
- If the first filled row is a P grade, the division by zero units fails.
- Import assumes every saved row has all three fields.
- The 120-unit target and the 40-row limit are hard-coded.

## License

[MIT](LICENSE)
