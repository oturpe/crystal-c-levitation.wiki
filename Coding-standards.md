Coding standards for Crystal C Levitation

## C++

### Names

All names except globals, constants and enums are in `camelCase`. Globals, constants and enums are `UPPER_CASE`. Acronyms are treaded as other words are, so read pdf operation of a pdf reader is `pdfReader::readPdf`. 

### Comments

Comments are used in [Javadoc][javadoc] style compatible with [Doxygen][dox].

[javadoc]: http://docs.oracle.com/javase/1.5.0/docs/tooldocs/windows/javadoc.html#documentationcomments
[dox]: http://www.stack.nl/~dimitri/doxygen/

### Includes

Includes are arranged into following categories in following order:

```C++
// Precompiled library dependencies
#include "Arduino.h"

// Source library dependencies
#include "lib/EEPROM/EEPROM.h"

// Project configuration
#include "CrystalCLevitation.h"

// In-project dependencies
#include "PositionSensor.h"
```

### Class declarations

All class declarations go to header files.

Contents of class are arranged in order of access in order of *public*, *protected* and *private*. Each keyword must appear at most once. Within access class, items are arranged first into following order and then alphabetically:

1. Constructors
2. Destructors
3. Implemented methods (both virtual and non-virtual)
4. Pure virtual methods
5. Member variables

Inline functions are never defined in the header. The `inl` file containing them must be included in the end of header file.

```C++
/**
 * Example class.
 */
class SubClass : public BaseClass {

public:

    /**
     * Does something inline.
     */
    inline void inlineMethod();

    /**
     * Does something in a virtual way.
     *
     * @return return value
     */
    virtual int virtualMethod();

    /**
     * Pure virtual method.
     *
     * @param parameter a parameter
     */
    virtual void pureVirtual(parameter) = 0;

protected:

    /**
     * Creates and initializes a new position sensor.
     *
     * This constructor is protected constructor because the class in abstract.
     *
     * @param param input parameter
     */
    SubClass(int param);

private:

    /**
     * Private default constructor to prevent usage.
     */
    SubClass();

    /** A member variable. */
    int memberVariable;

    /** Another member variable (a pointer actually). */
    byte * pointerToSomewhere;
};

#include "SubClass.inl"
```

### Method implementations

All method implementations go to source files in same order where they appear in header files. Helper functions and other stuff that is only needed within the source file do not need entry in header files and appear after everything else in the source file.

Extension for regular source files is `cpp` (compiled separately) and for inline definitions `inl` (included in headers).
