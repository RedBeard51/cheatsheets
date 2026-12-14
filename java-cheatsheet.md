# Java Cheat Sheet

Quick reference for Java projects, core syntax, OOP, Swing, JavaFX setup, and common fixes. Written for Eclipse on Mac (Windows shortcuts noted where they differ).

Placeholders in `<angle brackets>` get replaced with your own values (leave the brackets out).

## Contents

- [Project Setup in Eclipse](#project-setup-in-eclipse)
- [Compile and Run from Terminal](#compile-and-run-from-terminal)
- [Eclipse Shortcuts](#eclipse-shortcuts)
- [Class Layout](#class-layout)
- [Naming Conventions](#naming-conventions)
- [Types and Variables](#types-and-variables)
- [Strings and Formatting](#strings-and-formatting)
- [User Input](#user-input)
- [Control Flow](#control-flow)
- [Arrays and Collections](#arrays-and-collections)
- [OOP Essentials](#oop-essentials)
- [Exceptions](#exceptions)
- [Files](#files)
- [Dates and Times](#dates-and-times)
- [Money](#money)
- [Random Numbers](#random-numbers)
- [Swing](#swing)
- [JavaFX Setup](#javafx-setup)
- [Swing to JavaFX Translation](#swing-to-javafx-translation)
- [Javadoc and Comments](#javadoc-and-comments)
- [Unit Testing with JUnit 5](#unit-testing-with-junit-5)
- [Packaging a Runnable JAR](#packaging-a-runnable-jar)
- [Common Errors](#common-errors)
- [Tips and Gotchas](#tips-and-gotchas)

---

## Project Setup in Eclipse

**New project**

1. File > New > Java Project
2. Enter a project name and confirm the JRE (JDK version).
3. Uncheck **Create module-info.java file** unless you need modules (JavaFX projects may, see below).
4. Finish.

**New package**

Right-click `src` > New > Package > enter a lowercase name like `bankapp`.

**New class**

Right-click the package > New > Class > enter a name like `BankAccount`. Check **public static void main(String[] args)** only for the class that starts the program.

**Typical project structure**

```text
ProjectName/
├── src/
│   └── bankapp/
│       ├── BankApp.java          # launcher: main() only
│       ├── BankAccount.java      # logic / data
│       └── BankWindow.java       # GUI
├── bin/                          # compiled .class files (add to .gitignore)
├── .gitignore
└── README.md
```

**Run the file you're looking at, not the last one you ran**

Eclipse > Settings (Window > Preferences on Windows) > Run/Debug > Launching > select **Launch the selected resource or active editor**.

**Import an existing project (like a GitHub clone)**

File > Import > General > Existing Projects into Workspace > select the folder.

---

## Compile and Run from Terminal

Run from the project folder (the one that contains `src`):

```bash
javac -d bin src/<package>/*.java              # compile into bin/
java -cp bin <package>.<MainClass>             # run
java -version                                  # check Java version
```

Single file with no package (quick tests):

```bash
java Scratch.java                              # compiles and runs in one step
```

---

## Eclipse Shortcuts

| Action | Mac | Windows |
|---|---|---|
| Content assist (autocomplete) | `Ctrl+Space` | `Ctrl+Space` |
| Quick fix for an error | `Cmd+1` | `Ctrl+1` |
| Format code | `Cmd+Shift+F` | `Ctrl+Shift+F` |
| Organize imports | `Cmd+Shift+O` | `Ctrl+Shift+O` |
| Toggle comment | `Cmd+/` | `Ctrl+/` |
| Rename everywhere | `Cmd+Option+R` | `Alt+Shift+R` |
| Delete line | `Cmd+D` | `Ctrl+D` |
| Move line up/down | `Option+Up/Down` | `Alt+Up/Down` |
| Open any class | `Cmd+Shift+T` | `Ctrl+Shift+T` |
| Source menu (generate getters, setters, constructors, toString) | `Cmd+Option+S` | `Alt+Shift+S` |

Templates: type `main` or `sysout` then `Ctrl+Space`.

Lost a panel? Window > Show View > Package Explorer / Console / Problems. Window > Perspective > Reset Perspective restores the default layout.

---

## Class Layout

Standard order inside a class:

```java
package bankapp;

import java.util.ArrayList;                    // specific imports, not wildcards

/**
 * Represents a bank account with a balance.
 */
public class BankAccount {

    // 1. Constants
    private static final double OVERDRAFT_FEE = 30.0;

    // 2. Fields
    private final String accountId;
    private double balance;

    // 3. Constructors
    public BankAccount(String accountId, double startingBalance) {
        this.accountId = accountId;
        this.balance = startingBalance;
    }

    // 4. Public methods
    public void deposit(double amount) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Deposit must be positive");
        }
        balance += amount;
    }

    // 5. Getters and setters
    public double getBalance() {
        return balance;
    }

    // 6. Private helpers
    private boolean isOverdrawn() {
        return balance < 0;
    }
}
```

Launcher class (keeps `main` separate from the logic):

```java
package bankapp;

public class BankApp {
    public static void main(String[] args) {
        // start the program here
    }
}
```

Rules:

- One `public` class per file, and the file name must match it exactly (`BankAccount.java`).
- The `package` line must match the folder.
- Build objects in constructors, not in `main`.

---

## Naming Conventions

| Thing | Style | Example |
|---|---|---|
| Package | all lowercase | `bankapp` |
| Class / interface / enum | PascalCase | `CheckingAccount` |
| Method / variable | camelCase | `processWithdrawal`, `startingBalance` |
| Constant (`static final`) | UPPER_SNAKE_CASE | `OVERDRAFT_FEE` |
| Boolean | reads like a question | `isOverdrawn`, `hasHome` |

Reference style guide: Google Java Style Guide (https://google.github.io/styleguide/javaguide.html)

---

## Types and Variables

| Type | Holds | Example |
|---|---|---|
| `int` | whole numbers | `int count = 5;` |
| `long` | large whole numbers | `long views = 3_000_000_000L;` |
| `double` | decimals | `double rate = 0.05;` |
| `boolean` | true/false | `boolean done = false;` |
| `char` | one character | `char grade = 'A';` |
| `String` | text (an object, not a primitive) | `String name = "Troy";` |

```java
var list = new ArrayList<String>();            // var: type is inferred (local variables only)
int whole = (int) 9.99;                        // cast: 9 (cuts off, does not round)
long rounded = Math.round(9.5);                // 10
int n = Integer.parseInt("42");                // String to int
double d = Double.parseDouble("3.14");         // String to double
String s = String.valueOf(42);                 // number to String
```

**static vs final**

- `static` answers **"who owns it?"** The class owns it (one shared copy), not each object.
- `final` answers **"can it change?"** Once assigned, it can't be reassigned.
- `static final` together = a constant.

---

## Strings and Formatting

```java
a.equals(b)                                    // compare content (never use == for Strings)
a.equalsIgnoreCase(b)
s.length()
s.trim()                                       // remove leading/trailing spaces
s.isBlank()                                    // empty or only spaces
s.toLowerCase()  /  s.toUpperCase()
s.contains("abc")
s.substring(0, 3)
s.split(",")                                   // String[]
String.join(", ", list)
```

**printf / String.format**

```java
System.out.printf("Balance: $%,.2f%n", 1234.5);    // Balance: $1,234.50
String msg = String.format("%s has %d items", name, count);
```

| Code | Meaning |
|---|---|
| `%s` | String |
| `%d` | integer |
| `%.2f` | decimal, 2 places |
| `%,.2f` | decimal with comma separators |
| `%10s` / `%-10s` | right / left aligned in 10 spaces |
| `%%` | literal percent sign |
| `%n` | newline (correct for any OS, prefer over `\n` in printf) |

Text blocks (multi-line strings):

```java
String help = """
        Options:
          1. Deposit
          2. Withdraw
        """;
```

Build strings in a loop with `StringBuilder`:

```java
StringBuilder sb = new StringBuilder();
for (String day : days) {
    sb.append(day).append(" ");
}
String result = sb.toString();
```

---

## User Input

```java
import java.util.Scanner;

Scanner input = new Scanner(System.in);
System.out.print("Enter amount: ");
double amount = input.nextDouble();
input.nextLine();                              // clear the leftover Enter after nextInt/nextDouble
System.out.print("Enter name: ");
String name = input.nextLine();
input.close();                                 // only when the program is done reading input
```

Safer: read a whole line and parse it yourself.

```java
String line = input.nextLine().trim();
try {
    double value = Double.parseDouble(line);
} catch (NumberFormatException e) {
    System.out.println("Please enter a number.");
}
```

---

## Control Flow

```java
if (balance < 0) {
    // ...
} else if (balance == 0) {
    // ...
} else {
    // ...
}

for (int i = 0; i < 5; i++) { }                // counted loop
for (String day : days) { }                    // for-each loop
while (keepGoing) { }                          // loop while true
do { } while (keepGoing);                      // runs at least once

break;                                         // exit the loop
continue;                                      // skip to the next loop pass
```

Switch with arrows (no fall-through, no `break` needed):

```java
switch (choice) {
    case "deposit" -> deposit();
    case "withdraw" -> withdraw();
    case "quit", "exit" -> running = false;
    default -> System.out.println("Unknown option");
}

String label = switch (status) {               // switch that returns a value
    case "sold" -> "Sold";
    case "pending" -> "Pending sale";
    default -> "Available";
};
```

Ternary:

```java
String word = (count == 1) ? "item" : "items";
```

---

## Arrays and Collections

**Array** (fixed size)

```java
double[] temps = new double[7];
String[] days = {"Mon", "Tue", "Wed"};
temps[0] = 72.5;
int size = temps.length;                       // no parentheses for arrays
```

**ArrayList** (grows and shrinks)

```java
import java.util.ArrayList;
import java.util.List;

List<String> names = new ArrayList<>();        // declare as List, create as ArrayList
names.add("Troy");
names.get(0);                                  // parentheses, not brackets
names.set(0, "Tom");
names.remove("Tom");
names.size();                                  // method, unlike array .length
names.contains("Troy");
names.isEmpty();
```

Lists can't hold primitives. Use the wrapper class: `List<Integer>`, `List<Double>`.

**HashMap** (key/value lookup)

```java
import java.util.HashMap;
import java.util.Map;

Map<String, Double> balances = new HashMap<>();
balances.put("A100", 500.0);
balances.get("A100");                          // 500.0, or null if missing
balances.getOrDefault("Z999", 0.0);
balances.containsKey("A100");
for (Map.Entry<String, Double> entry : balances.entrySet()) {
    System.out.println(entry.getKey() + ": " + entry.getValue());
}
```

**Sorting**

```java
import java.util.Collections;
import java.util.Comparator;

Collections.sort(names);                       // alphabetical
names.sort(Comparator.reverseOrder());
accounts.sort(Comparator.comparing(BankAccount::getBalance));  // by a field
```

**Streams** (filter, transform, total)

```java
double total = temps.stream().mapToDouble(Double::doubleValue).sum();
List<String> longNames = names.stream()
        .filter(n -> n.length() > 4)
        .toList();
```

| Need | Use |
|---|---|
| Fixed number of items | array |
| List that changes size | `ArrayList` |
| Look things up by a key | `HashMap` |
| No duplicates | `HashSet` |
| First in, first out | `ArrayDeque` (as a queue) |

---

## OOP Essentials

**Access modifiers**

| Modifier | Same class | Same package | Subclass in other package | Everywhere |
|---|---|---|---|---|
| `private` | yes | no | no | no |
| (none) package-private | yes | yes | no | no |
| `protected` | yes | yes | yes | no |
| `public` | yes | yes | yes | yes |

Default choice: fields `private`, methods `public` only if other classes need them.

**Constructors**

```java
public BankAccount() {
    this("UNKNOWN", 0.0);                      // call another constructor in this class
}
```

**Inheritance and overriding**

```java
public class CheckingAccount extends BankAccount {

    private double interestRate;

    public CheckingAccount(String id, double balance, double interestRate) {
        super(id, balance);                    // must be the first line
        this.interestRate = interestRate;
    }

    @Override                                  // compiler checks the signature matches
    public String toString() {
        return "Checking " + super.toString();
    }
}
```

**Overloading vs overriding**

| | Overloading | Overriding |
|---|---|---|
| Where | same class | subclass |
| Signature | different parameters | same parameters |
| Decided | compile time | run time |

**Polymorphism in one line:** the reference type decides what you *can* call, and the object type decides what *actually runs*.

```java
BankAccount acct = new CheckingAccount("C1", 100, 0.02);
acct.toString();                               // runs CheckingAccount's version
```

**Abstract class vs interface**

```java
public abstract class Shape {                  // can't create a Shape directly
    public abstract double area();             // subclasses must implement
}

public interface Printable {                   // a capability any class can add
    void print();
}

public class Circle extends Shape implements Printable { ... }
```

A class can extend one class but implement many interfaces.

**Enum** (fixed set of options)

```java
public enum SaleStatus { AVAILABLE, PENDING, SOLD }

SaleStatus status = SaleStatus.PENDING;
```

**Record** (Java 16+, simple data holder with constructor, getters, equals, hashCode, and toString generated)

```java
public record Transaction(String type, double amount) { }

Transaction t = new Transaction("deposit", 50.0);
t.amount();                                    // 50.0 (no "get" prefix)
```

**equals, hashCode, toString**

- Printing an object calls `toString()`. The default prints `ClassName@hexHashCode`, so override it.
- If you override `equals`, also override `hashCode`. Objects that are equal must have the same hash code.
- Eclipse can generate all three: Source menu > Generate.

---

## Exceptions

**Checked vs unchecked**

| | Checked | Unchecked |
|---|---|---|
| Compiler forces handling? | yes (catch or `throws`) | no |
| Usually means | outside problem (missing file, network) | bug in the code |
| Examples | `IOException`, `FileNotFoundException` | `NullPointerException`, `IllegalArgumentException`, `ArrayIndexOutOfBoundsException` |
| Rule | extends `Exception` | extends `RuntimeException` |

**Catch**

```java
try {
    double amount = Double.parseDouble(text);
    account.withdraw(amount);
} catch (NumberFormatException e) {
    System.out.println("Not a number");
} catch (IllegalArgumentException | IllegalStateException e) {   // multi-catch
    System.out.println(e.getMessage());
} finally {
    // always runs, error or not
}
```

**Throw** (reject bad input inside a method)

```java
if (amount <= 0) {
    throw new IllegalArgumentException("Amount must be positive");
}
```

**Declare** (let the caller handle a checked exception)

```java
public void save() throws IOException { ... }
```

**try-with-resources** (closes files and scanners automatically)

```java
try (BufferedReader reader = Files.newBufferedReader(Path.of("data.txt"))) {
    String line;
    while ((line = reader.readLine()) != null) {
        System.out.println(line);
    }
} catch (IOException e) {
    System.out.println("Could not read file: " + e.getMessage());
}
```

**Custom exception**

```java
public class InsufficientFundsException extends Exception {
    public InsufficientFundsException(String message) {
        super(message);
    }
}
```

Catch the most specific exception you can. `catch (Exception e)` hides real bugs.

---

## Files

Modern way with `java.nio.file`:

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardOpenOption;
import java.util.List;

Path file = Path.of("log.txt");                // relative to where the program runs (project folder in Eclipse)

// Overwrite
Files.writeString(file, text);

// Append (create if missing)
Files.writeString(file, text + System.lineSeparator(),
        StandardOpenOption.CREATE, StandardOpenOption.APPEND);

// Read
String all = Files.readString(file);
List<String> lines = Files.readAllLines(file);

// Check
Files.exists(file);
```

All of these throw `IOException`, so wrap them in try/catch.

Older style you'll see in tutorials:

```java
try (PrintWriter out = new PrintWriter(new FileWriter("log.txt", true))) {   // true = append
    out.println(text);
}
```

---

## Dates and Times

```java
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

LocalDateTime now = LocalDateTime.now();
DateTimeFormatter fmt = DateTimeFormatter.ofPattern("MM/dd/yyyy h:mm a");
String stamp = now.format(fmt);                // 12/13/2026 10:15 PM

LocalDate today = LocalDate.now();
LocalDate due = today.plusDays(30);
```

| Pattern | Output |
|---|---|
| `yyyy-MM-dd` | 2026-12-13 |
| `MM/dd/yyyy` | 12/13/2026 |
| `EEEE, MMMM d` | Sunday, December 13 |
| `HH:mm:ss` | 22:15:07 (24-hour) |
| `h:mm a` | 10:15 PM |

Capital `MM` is month, lowercase `mm` is minutes.

---

## Money

`double` can't store most decimals exactly (`0.1 + 0.2` is `0.30000000000000004`). Real financial code uses `BigDecimal`. Use `double` only when an assignment specifies it.

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

BigDecimal balance = new BigDecimal("100.00");         // use a String, not a double
balance = balance.add(new BigDecimal("25.50"));        // immutable: reassign the result
balance = balance.subtract(new BigDecimal("30.00"));
balance = balance.setScale(2, RoundingMode.HALF_UP);
boolean negative = balance.compareTo(BigDecimal.ZERO) < 0;   // compare with compareTo, not ==
```

Currency formatting:

```java
import java.text.NumberFormat;
import java.util.Locale;

NumberFormat currency = NumberFormat.getCurrencyInstance(Locale.US);
currency.format(1234.5);                       // $1,234.50
```

---

## Random Numbers

```java
import java.util.Random;

Random rand = new Random();
int die = rand.nextInt(1, 7);                  // 1 to 6 (Java 17+: start inclusive, end exclusive)
int index = rand.nextInt(10);                  // 0 to 9
double d = rand.nextDouble();                  // 0.0 to just under 1.0
boolean coin = rand.nextBoolean();
```

Random number in a range of decimals:

```java
float value = start + rand.nextFloat() * (end - start);
```

Same sequence every run (useful for testing):

```java
Random seeded = new Random(42);
```

---

## Swing

Built into every JDK, no setup needed.

**Launcher**

```java
import javax.swing.SwingUtilities;

public class MenuApp {
    public static void main(String[] args) {
        SwingUtilities.invokeLater(MainWindow::new);   // build the GUI on the Swing thread
    }
}
```

**Window class** (build from the inside out, `setVisible(true)` last)

```java
import java.awt.FlowLayout;
import javax.swing.JFrame;
import javax.swing.JMenu;
import javax.swing.JMenuBar;
import javax.swing.JMenuItem;
import javax.swing.JScrollPane;
import javax.swing.JTextArea;

public class MainWindow extends JFrame {

    private final JTextArea textArea = new JTextArea(5, 30);

    public MainWindow() {
        super("Window Title");

        // 1. Components
        JMenuBar menuBar = new JMenuBar();
        JMenu menu = new JMenu("Options");
        JMenuItem exitItem = new JMenuItem("Exit");

        // 2. Wire events
        exitItem.addActionListener(e -> System.exit(0));

        // 3. Assemble
        menu.add(exitItem);
        menuBar.add(menu);
        setJMenuBar(menuBar);

        getContentPane().setLayout(new FlowLayout());
        getContentPane().add(new JScrollPane(textArea));

        // 4. Window settings
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setSize(500, 300);                     // or pack() to size around the contents
        setLocationRelativeTo(null);           // center on screen
        setVisible(true);                      // always last
    }
}
```

**Common components**

| Component | Use |
|---|---|
| `JFrame` | the window |
| `JPanel` | a container to group components |
| `JLabel` | display text |
| `JButton` | clickable button |
| `JTextField` | one-line input |
| `JTextArea` | multi-line text (wrap in `JScrollPane`) |
| `JMenuBar` > `JMenu` > `JMenuItem` | top menu |
| `JComboBox` | dropdown selector |
| `JCheckBox` / `JRadioButton` | options |
| `JOptionPane` | quick popup dialogs |

**Layouts**

| Layout | Behavior | Default for |
|---|---|---|
| `FlowLayout` | left to right, wraps | `JPanel` |
| `BorderLayout` | NORTH, SOUTH, EAST, WEST, CENTER | `JFrame` content pane |
| `GridLayout(rows, cols)` | equal-size grid | |
| `GridBagLayout` | flexible grid, resizes well | |
| `BoxLayout` | single row or column | |

GridBagLayout example:

```java
JPanel panel = new JPanel(new GridBagLayout());
GridBagConstraints gbc = new GridBagConstraints();
gbc.insets = new Insets(5, 5, 5, 5);           // spacing around each cell
gbc.fill = GridBagConstraints.HORIZONTAL;

gbc.gridx = 0; gbc.gridy = 0;
panel.add(new JLabel("Amount:"), gbc);

gbc.gridx = 1; gbc.weightx = 1.0;              // this column stretches when resized
panel.add(amountField, gbc);
```

**Events**

```java
button.addActionListener(e -> deposit());      // lambda: e is the event
button.addActionListener(this::deposit);       // method reference (method must take an ActionEvent)
```

Unused event parameter on Java 22+: `button.addActionListener(_ -> deposit());`

Window closing:

```java
addWindowListener(new WindowAdapter() {
    @Override
    public void windowClosing(WindowEvent e) {
        // show final balance, save, etc.
    }
});
```

**Dialogs**

```java
JOptionPane.showMessageDialog(this, "Deposit complete");
String input = JOptionPane.showInputDialog(this, "Starting balance:");   // null if canceled
int choice = JOptionPane.showConfirmDialog(this, "Exit?", "Confirm", JOptionPane.YES_NO_OPTION);
if (choice == JOptionPane.YES_OPTION) { ... }
```

**Colors**

```java
import java.awt.Color;

getContentPane().setBackground(new Color(30, 105, 190));        // RGB 0-255
Color green = Color.getHSBColor(120f / 360f, 0.8f, 0.9f);        // hue, saturation, brightness (0.0-1.0)
String hex = String.format("#%06X", green.getRGB() & 0xFFFFFF);  // color as #RRGGBB
```

Color picker hues: 0 red, 60 yellow, 120 green, 240 blue. Divide degrees by 360 for `getHSBColor`.

**Swing tips**

- Set the background on `getContentPane()`, not the frame itself.
- A component that fills the whole window hides the background color.
- Multi-line `JLabel` text: `"<html>Line one<br>Line two</html>"`.
- Eclipse warning "serializable class has no definition of serialVersionUID" on a class that extends `JFrame` is harmless. Add `private static final long serialVersionUID = 1L;` to clear it.
- An exception inside a listener doesn't close the window. The action just fails, and the stack trace goes to the console. Check the Console when "nothing happens."

---

## JavaFX Setup

JavaFX was removed from the JDK after Java 8. On Java 11 and newer, it has to be added separately. Pick one option.

### Option A: JDK with JavaFX included (easiest)

1. Download **Liberica JDK "Full"** (BellSoft) or **Azul Zulu JDK FX** for your Java version and chip (Apple Silicon = aarch64).
2. Eclipse > Settings > Java > Installed JREs > Add > Standard VM > select the JDK folder.
3. In the project: right-click > Build Path > Configure Build Path > Libraries > select the JRE System Library > Edit > choose the new JDK.

JavaFX imports now work like Swing, with no extra run settings.

### Option B: JavaFX SDK with a standard JDK

1. Download the JavaFX **SDK** from https://gluonhq.com/products/javafx/ matching your Java version and chip. Unzip it somewhere permanent (for example `~/Java/javafx-sdk-<version>`).
2. Eclipse > Settings > Java > Build Path > User Libraries > New > name it `JavaFX` > Add External JARs > select every `.jar` in the SDK's `lib` folder.
3. Project > right-click > Build Path > Configure Build Path > Libraries > **Classpath** > Add Library > User Library > `JavaFX`.
4. Run > Run Configurations > your app > Arguments > **VM arguments**:

```text
--module-path "/Users/<you>/Java/javafx-sdk-<version>/lib" --add-modules javafx.controls,javafx.fxml
```

5. Mac only: on the same Arguments tab, uncheck **Use the -XstartOnFirstThread argument when launching with SWT**. If it stays checked, the JavaFX window can hang or never appear.

If the project has a `module-info.java`, add:

```java
module <ProjectName> {
    requires javafx.controls;
    exports <package>;                         // JavaFX must be able to reach your Application class
}
```

### Option C: Maven (how real projects do it)

The build tool downloads JavaFX automatically for anyone who opens the project. In `pom.xml`:

```xml
<dependencies>
    <dependency>
        <groupId>org.openjfx</groupId>
        <artifactId>javafx-controls</artifactId>
        <version><javafx-version></version>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.openjfx</groupId>
            <artifactId>javafx-maven-plugin</artifactId>
            <version><plugin-version></version>
            <configuration>
                <mainClass><package>.<MainClass></mainClass>
            </configuration>
        </plugin>
    </plugins>
</build>
```

```bash
mvn javafx:run
```

Look up current versions at https://openjfx.io

### Minimal JavaFX app

```java
import javafx.application.Application;
import javafx.scene.Scene;
import javafx.scene.control.Menu;
import javafx.scene.control.MenuBar;
import javafx.scene.control.MenuItem;
import javafx.scene.control.TextArea;
import javafx.scene.layout.BorderPane;
import javafx.stage.Stage;

public class MenuFxApp extends Application {

    @Override
    public void start(Stage stage) {
        TextArea textArea = new TextArea();

        MenuItem exitItem = new MenuItem("Exit");
        exitItem.setOnAction(e -> stage.close());

        Menu menu = new Menu("Options");
        menu.getItems().add(exitItem);

        MenuBar menuBar = new MenuBar(menu);

        BorderPane root = new BorderPane();
        root.setTop(menuBar);
        root.setCenter(textArea);

        stage.setScene(new Scene(root, 500, 300));
        stage.setTitle("Window Title");
        stage.show();
    }

    public static void main(String[] args) {
        launch(args);                          // inside the class
    }
}
```

Background color: `root.setStyle("-fx-background-color: #2E8B57;");`

Anyone who runs a JavaFX project needs JavaFX set up too. Anyone who only reads the code on GitHub doesn't.

---

## Swing to JavaFX Translation

| Swing | JavaFX |
|---|---|
| `JFrame` | `Stage` |
| content pane | `Scene` + root `Pane` |
| `JPanel` | `Pane`, `VBox`, `HBox`, `GridPane` |
| `BorderLayout` | `BorderPane` |
| `GridBagLayout` | `GridPane` |
| `JButton` | `Button` |
| `JLabel` | `Label` |
| `JTextField` | `TextField` |
| `JTextArea` | `TextArea` |
| `JMenuBar` / `JMenu` / `JMenuItem` | `MenuBar` / `Menu` / `MenuItem` |
| `JOptionPane` | `Alert`, `TextInputDialog` |
| `addActionListener(...)` | `setOnAction(...)` |
| `SwingUtilities.invokeLater` | `Application.launch` |
| `setVisible(true)` | `stage.show()` |

---

## Javadoc and Comments

```java
/**
 * Withdraws money and applies the overdraft fee if the balance goes negative.
 *
 * @param amount the amount to withdraw, must be positive
 * @return the balance after the withdrawal
 * @throws IllegalArgumentException if amount is zero or negative
 */
public double processWithdrawal(double amount) { ... }
```

- `/** */` Javadoc on classes and public methods.
- `//` for short notes inside methods and on private helpers.
- Comment **why**, not what. `balance += amount;` doesn't need "add amount to balance."
- Type `/**` above a method and press Enter for Eclipse to fill in the tags.
- Generate HTML docs: Project > Generate Javadoc.

---

## Unit Testing with JUnit 5

Eclipse: right-click the class > New > JUnit Test Case > select JUnit Jupiter > Finish (accept adding JUnit 5 to the build path).

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

import org.junit.jupiter.api.Test;

class BankAccountTest {

    @Test
    void depositIncreasesBalance() {
        BankAccount account = new BankAccount("A1", 100.0);
        account.deposit(50.0);
        assertEquals(150.0, account.getBalance(), 0.001);   // last value = allowed rounding difference
    }

    @Test
    void negativeDepositThrows() {
        BankAccount account = new BankAccount("A1", 100.0);
        assertThrows(IllegalArgumentException.class, () -> account.deposit(-5.0));
    }
}
```

Run: right-click the test file > Run As > JUnit Test. Green bar = all passed.

---

## Packaging a Runnable JAR

Eclipse: File > Export > Java > Runnable JAR file > choose the launch configuration > Finish.

Terminal:

```bash
javac -d bin src/<package>/*.java
jar --create --file app.jar --main-class <package>.<MainClass> -C bin .
java -jar app.jar
```

---

## Common Errors

| Message | Usual cause |
|---|---|
| `cannot find symbol` | typo, missing import, or variable declared in another scope |
| `class X is public, should be declared in a file named X.java` | file name and class name don't match |
| `non-static method cannot be referenced from a static context` | calling an instance method from `main`; create an object first |
| `missing return statement` | a path through the method doesn't return |
| `incompatible types: possible lossy conversion from double to int` | needs a cast `(int)` or a different type |
| `unreachable statement` | code after `return`, `break`, or `throw` |
| `<identifier> expected` | code sitting outside a method, or a missing brace |
| `NullPointerException` | calling a method on something that is `null` |
| `NumberFormatException` | parsing text that isn't a number |
| `InputMismatchException` | `Scanner.nextInt()` got non-numeric input |
| `ArrayIndexOutOfBoundsException` / `IndexOutOfBoundsException` | index below 0 or at/above the size |
| `StackOverflowError` | recursion with no base case |
| Eclipse: "Selection does not contain a main type" | the file you're running has no `main` |
| Eclipse: red errors on `javafx` imports | JavaFX not set up for this project (see JavaFX Setup) |

Reading a stack trace: start at the top line for the error type, then find the first line that names **your** file and line number.

---

## Tips and Gotchas

- `==` compares whether two objects are the same object. Use `.equals()` for Strings and objects.
- Integer division drops the decimal: `5 / 2` is `2`. Use `5 / 2.0` or cast for `2.5`.
- After `nextInt()` or `nextDouble()`, call `nextLine()` once before reading text.
- `final` on fields that never change after the constructor.
- Constants for magic numbers: `OVERDRAFT_FEE` instead of `30` scattered through the code.
- Keep `main` short. It should create objects and start the program.
- Keep logic classes free of GUI code, so the same `BankAccount` works in a console app, Swing, or JavaFX.
- Use specific imports. `Cmd+Shift+O` cleans them up. Wildcards cause conflicts: `java.awt.*` and `java.util.*` both contain a `List`, which gives a "reference to List is ambiguous" error.
- `Cmd+Shift+F` before every commit for consistent formatting.
- Check the **Problems** view for every error in the project at once.
- Add `bin/` and `.DS_Store` to `.gitignore` in every Java repo.
