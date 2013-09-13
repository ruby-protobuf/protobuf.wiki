### Messages

Given the following compiled definition of a `Foo::User`:

```ruby
# lib/foo/user.pb.rb
module Foo
  class States < ::Protobuf::Enum
    define :ALABAMA, 1
    #...
  end

  class User < ::Protobuf::Message; end
  class Address < ::Protobuf::Message; end

  class User
    optional ::Protobuf::Field::StringField, :first_name, 1
    optional ::Protobuf::Field::StringField, :last_name, 2
    optional ::Foo::Address, :address, 3
    optional ::Protobuf::Field::BoolField, :is_active, 4
  end

  class Address
    optional ::Protobuf::Field::StringField, :street, 1
    optional ::Protobuf::Field::StringField, :city, 2
    optional ::Foo::States, :state, 3
    optional ::Protobuf::Field::Int32, :zip_code, 4
  end
end
```

We can require the `.pb.rb` file and create user objects in a similar style to working with a `Struct`. New objects can use dot-notation or bracket-notation to get/set fields from the proto object. You can also instantiate new protos with a hash where keys are the field names. Any keys not corresponding to defined fields are silently discarded. 

Whether using a the setter method or passing in values via hash, the value is processed by the same code that will reject bad values. Notice in the example below that we can assign fields of a Message type either with the object of that type or a hash. If a hash is given the type is simply instantiated with that hash and assigned.

```ruby
require 'lib/foo/user.pb'

user = Foo::User.new

# dot notation reading/writing fields
user.first_name = "Lloyd"
user.last_name = "Christmas"
user.first_name         # => "Lloyd"
user.last_name          # => "Christmas"

# bracket notation reading/writing fields
user[:first_name] = "Harry"
user[:last_name] = "Dunne"
user[:first_name]        # => "Harry"
user[:last_name]         # => "Dunne"

# assign whole message instances
user.address = Foo::Address.new({ :street => '21 Jump Street',
                                  :city => 'Alphaville',
                                  :state => Foo::States::CALIFORNIA,
                                  :zip_code => 12345 })

# or pass in the fields as a hash to the initializer (nested hashes are perfectly acceptable)
user = Foo::User.new({ :first_name => "Lloyd",
                       :last_name => "Christmas",
                       :address => { :street => '21 Jump Street',
                                     :city => 'Alphaville',
                                     :state => Foo::States::CALIFORNIA,
                                     :zip_code => 12345 } })
user.first_name     # => Lloyd
user.last_name     # => Christmas
```

#### Checking value presence

With a message instance you can check for the presence of certain values.

```ruby
user = Foo::User.new(:first_name => 'Bob', :last_name => nil)
user.has_field?(:first_name)                   # => true
user.has_field?(:address)                      # => false
user.has_field?(:last_name)                    # => true (because we set the field, even if it was nil)
user.respond_to_has_and_present?(:last_name)  # => false (check if the field has been set and the value is "present?")
```

#### Predicate Boolean Fields

Any message that defines a boolean field will provide a predicate getter method in addition to the normal getter.

```ruby
user = Foo::User.new
user.is_active     # => false
user.is_active?    # => false
user.is_active = true
user.is_active     # => true
user.is_active?    # => true
```

### Enums

```ruby
# lib/foo/user.pb.rb
module Foo
  class States < ::Protobuf::Enum
    define :ALABAMA, 1
    define :ALASKA, 2
    define :ARIZONA, 3
    #...
  end
end
```

A class that inherits from `Protobuf::Enum` has a very simple interface. Any `define`d value becomes a constant in the class' namespace. Each `EnumValue` object has a `name` and a `value` (alternately accessed via `to_i`).

```ruby
# Access an EnumValue directly by the named constant
Foo::States::ALABAMA               # => 1
Foo::States::ALABAMA.to_i          # => 1 (preferred method)
Foo::States::ALABAMA.value         # => 1 (remains for backwards compatability)
Foo::States::ALABAMA.name          # => :ALABAMA
```

Constant access is nice if you know the name, but if you only have the value or name in a variable, use `Enum.fetch` to get the corresponding `EnumValue`. There are other access methods if you have an integer value or a string/symbol name, but fetch handles all those cases (and more), so use it.

```ruby
user.address.state                                   # => 1
enum_state = Foo::States.fetch(user.address.state)    # => Foo::State::ALABAMA
```

If you wish to programmatically access all of the defined values in an enum, you can either use `.constants` or `.values`. The `.values` class method returns a hash of all of the defined `EnumValue` values, keyed by symbol name.

```ruby
Foo::States.constants            # => [ :ALABAMA, :ALASKA, :ARKANSAS, ... ]
Foo::States.values.keys          # => [ :ALABAMA, :ALASKA, :ARKANSAS, ... ]
```

* * *

Next: [Serialization](https://github.com/localshred/protobuf/wiki/Serialization)  
Back: [Compiling Defintions](https://github.com/localshred/protobuf/wiki/Compiling-Definitions)