# Pydantic - 100 Important Questions & Answers

## Fundamentals (Q1-Q20)

### Q1: What is Pydantic?
**A:** Pydantic is a data validation and settings management library using Python type annotations. It validates data at runtime, provides clear error messages, and ensures type safety while being extremely fast (implemented in Rust core from v2).

### Q2: Why use Pydantic?
**A:** Pydantic offers automatic data validation, type coercion, clear error messages, JSON schema generation, IDE support, performance (Rust-based), integration with FastAPI, dataclass compatibility, and reduces boilerplate code.

### Q3: How do you install Pydantic?
**A:**
```bash
# Pydantic v2 (recommended)
pip install pydantic

# With email validation support
pip install 'pydantic[email]'

# With all optional dependencies
pip install 'pydantic[all]'
```

### Q4: What is the difference between Pydantic v1 and v2?
**A:** v2 has a Rust core (14x faster), improved type system, better validation, model_validate() instead of parse_obj(), ConfigDict instead of Config class, field_validator decorator changes, and breaking API changes.

### Q5: How do you create a basic Pydantic model?
**A:**
```python
from pydantic import BaseModel

class User(BaseModel):
    id: int
    name: str
    email: str
    is_active: bool = True
```

### Q6: How does Pydantic validate data?
**A:** When you instantiate a model, Pydantic validates each field against its type annotation, performs type coercion where possible, runs custom validators, and raises ValidationError if validation fails.

### Q7: What is BaseModel?
**A:** BaseModel is the core class in Pydantic. All models inherit from it to gain validation, serialization, and configuration capabilities. It provides methods like model_validate(), model_dump(), and model_json().

### Q8: How do you handle validation errors?
**A:**
```python
from pydantic import ValidationError

try:
    user = User(id="invalid", name="John", email="test@example.com")
except ValidationError as e:
    print(e.json())  # JSON formatted errors
    print(e.errors())  # List of error dicts
```

### Q9: What is type coercion in Pydantic?
**A:** Pydantic automatically converts compatible types (e.g., "123" string to 123 int, "true" to True). This is called type coercion. Use strict mode to disable it.

### Q10: What are Field validators?
**A:** Validators are functions decorated with @field_validator that perform custom validation logic on fields. They run after type validation and can transform or validate values.

### Q11: How do you set default values?
**A:**
```python
from pydantic import BaseModel, Field

class User(BaseModel):
    name: str
    age: int = 18  # Simple default
    email: str = Field(default="user@example.com")
    created_at: datetime = Field(default_factory=datetime.now)
```

### Q12: What is Field() in Pydantic?
**A:** Field() is a function that provides additional metadata and constraints for model fields, including default values, validation rules, descriptions, examples, aliases, and more.

### Q13: How do you make fields optional?
**A:**
```python
from typing import Optional

class User(BaseModel):
    name: str
    age: Optional[int] = None  # Optional field
    email: str | None = None    # Python 3.10+ syntax
```

### Q14: What is model_validate()?
**A:** model_validate() is the v2 method to create a model instance from a dictionary or object, with validation. It replaces v1's parse_obj().
```python
data = {"id": 1, "name": "John", "email": "john@example.com"}
user = User.model_validate(data)
```

### Q15: What is model_dump()?
**A:** model_dump() converts a Pydantic model to a dictionary. It replaces v1's dict() method.
```python
user_dict = user.model_dump()
user_dict_exclude = user.model_dump(exclude={"password"})
```

### Q16: How do you serialize to JSON?
**A:**
```python
json_str = user.model_dump_json()  # Returns JSON string
json_str_indent = user.model_dump_json(indent=2)  # Pretty print
```

### Q17: What is model_json_schema()?
**A:** model_json_schema() generates a JSON Schema representation of the model, useful for API documentation and validation.
```python
schema = User.model_json_schema()
```

### Q18: How do you parse JSON strings?
**A:**
```python
json_data = '{"id": 1, "name": "John", "email": "john@example.com"}'
user = User.model_validate_json(json_data)
```

### Q19: What is the difference between BaseModel and dataclass?
**A:** Pydantic BaseModel provides runtime validation, serialization, JSON schema generation, and more features. Python dataclass only provides structure. Pydantic also supports @pydantic.dataclasses.dataclass for enhanced dataclasses.

### Q20: Can Pydantic work with existing dataclasses?
**A:**
```python
from pydantic.dataclasses import dataclass

@dataclass
class User:
    name: str
    age: int
# Now has Pydantic validation
```

## Validation & Constraints (Q21-Q40)

### Q21: How do you add field constraints?
**A:**
```python
from pydantic import Field

class User(BaseModel):
    name: str = Field(min_length=1, max_length=50)
    age: int = Field(gt=0, le=120)  # 0 < age <= 120
    email: str = Field(pattern=r'^[\w\.-]+@[\w\.-]+\.\w+$')
```

### Q22: What constraint options are available for strings?
**A:** min_length, max_length, pattern (regex), strip_whitespace, to_lower, to_upper, strict (no coercion).

### Q23: What constraint options are available for numbers?
**A:** gt (greater than), ge (greater or equal), lt (less than), le (less or equal), multiple_of, strict, allow_inf_nan.

### Q24: How do you create custom validators?
**A:**
```python
from pydantic import field_validator

class User(BaseModel):
    email: str

    @field_validator('email')
    @classmethod
    def validate_email(cls, v):
        if '@' not in v:
            raise ValueError('Invalid email')
        return v.lower()
```

### Q25: How do you validate multiple fields together?
**A:**
```python
from pydantic import model_validator

class User(BaseModel):
    password: str
    confirm_password: str

    @model_validator(mode='after')
    def check_passwords_match(self):
        if self.password != self.confirm_password:
            raise ValueError('Passwords do not match')
        return self
```

### Q26: What is the difference between 'before' and 'after' mode in validators?
**A:** 'before' mode runs before Pydantic's type validation (receives raw input). 'after' mode runs after type validation (receives parsed/coerced values). Use 'after' for most cases.

### Q27: How do you reuse validators across fields?
**A:**
```python
@field_validator('email', 'backup_email', 'contact_email')
@classmethod
def validate_emails(cls, v):
    return v.lower().strip()
```

### Q28: How do you validate list items?
**A:**
```python
from typing import List

class TodoList(BaseModel):
    tasks: List[str] = Field(min_length=1, max_length=100)

    @field_validator('tasks')
    @classmethod
    def validate_tasks(cls, v):
        return [task.strip() for task in v if task.strip()]
```

### Q29: How do you use custom types?
**A:**
```python
from pydantic import field_validator
from typing import Annotated

def validate_positive(v: int) -> int:
    if v <= 0:
        raise ValueError('must be positive')
    return v

PositiveInt = Annotated[int, Field(gt=0)]

class Product(BaseModel):
    price: PositiveInt
```

### Q30: What are Pydantic's built-in types?
**A:** EmailStr, HttpUrl, PostgresDsn, RedisDsn, FilePath, DirectoryPath, IPvAnyAddress, UUID1/UUID3/UUID4/UUID5, SecretStr, SecretBytes, PaymentCardNumber, ByteSize, etc.

### Q31: How do you validate email addresses?
**A:**
```python
from pydantic import EmailStr, BaseModel

class User(BaseModel):
    email: EmailStr  # Requires: pip install 'pydantic[email]'
```

### Q32: How do you validate URLs?
**A:**
```python
from pydantic import HttpUrl

class Website(BaseModel):
    url: HttpUrl

# Validates URL format automatically
```

### Q33: How do you handle sensitive data?
**A:**
```python
from pydantic import SecretStr

class User(BaseModel):
    password: SecretStr

user = User(password="secret123")
print(user.password)  # SecretStr('**********')
print(user.password.get_secret_value())  # 'secret123'
```

### Q34: How do you validate file paths?
**A:**
```python
from pydantic import FilePath, DirectoryPath

class Config(BaseModel):
    input_file: FilePath  # Must exist
    output_dir: DirectoryPath  # Must exist and be a directory
```

### Q35: How do you validate dates and times?
**A:**
```python
from datetime import datetime, date
from pydantic import Field, field_validator

class Event(BaseModel):
    event_date: date
    created_at: datetime = Field(default_factory=datetime.now)

    @field_validator('event_date')
    @classmethod
    def not_in_past(cls, v):
        if v < date.today():
            raise ValueError('Event date cannot be in the past')
        return v
```

### Q36: How do you validate enums?
**A:**
```python
from enum import Enum

class Status(str, Enum):
    ACTIVE = "active"
    INACTIVE = "inactive"
    PENDING = "pending"

class User(BaseModel):
    status: Status

# Automatically validates against enum values
```

### Q37: How do you use regex patterns?
**A:**
```python
from pydantic import Field
import re

class Product(BaseModel):
    sku: str = Field(pattern=r'^[A-Z]{3}-\d{4}$')
    # Matches format like: ABC-1234
```

### Q38: How do you validate nested models?
**A:**
```python
class Address(BaseModel):
    street: str
    city: str
    zipcode: str

class User(BaseModel):
    name: str
    address: Address

# Validates nested structure
user = User(name="John", address={"street": "123 Main", "city": "NYC", "zipcode": "10001"})
```

### Q39: How do you validate dictionaries with specific keys?
**A:**
```python
from typing import Dict

class Config(BaseModel):
    settings: Dict[str, int]  # Keys are strings, values are integers
    metadata: Dict[str, str] = Field(default_factory=dict)
```

### Q40: How do you make validation strict?
**A:**
```python
from pydantic import ConfigDict

class StrictUser(BaseModel):
    model_config = ConfigDict(strict=True)

    age: int  # Won't accept "123" string, only int
    name: str
```

## Configuration & Settings (Q41-Q55)

### Q41: What is ConfigDict?
**A:** ConfigDict (v2) is a dictionary used to configure model behavior, replacing the Config class from v1. It controls validation, serialization, and other model behaviors.

### Q42: How do you configure a model?
**A:**
```python
from pydantic import ConfigDict

class User(BaseModel):
    model_config = ConfigDict(
        str_strip_whitespace=True,
        validate_default=True,
        frozen=True
    )
```

### Q43: What are common ConfigDict options?
**A:** str_strip_whitespace, str_to_lower, str_to_upper, validate_default, validate_assignment, frozen, extra, populate_by_name, arbitrary_types_allowed, use_enum_values.

### Q44: How do you make a model immutable?
**A:**
```python
class User(BaseModel):
    model_config = ConfigDict(frozen=True)

    name: str

user = User(name="John")
user.name = "Jane"  # Raises ValidationError
```

### Q45: How do you allow extra fields?
**A:**
```python
class User(BaseModel):
    model_config = ConfigDict(extra='allow')  # or 'forbid', 'ignore'

    name: str

user = User(name="John", age=30)  # age is allowed
```

### Q46: How do you use field aliases?
**A:**
```python
from pydantic import Field

class User(BaseModel):
    name: str = Field(alias='userName')
    email: str = Field(alias='emailAddress')

user = User(userName="John", emailAddress="john@example.com")
print(user.name)  # "John"
```

### Q47: How do you populate models by field name or alias?
**A:**
```python
class User(BaseModel):
    model_config = ConfigDict(populate_by_name=True)

    name: str = Field(alias='userName')

# Both work now
user1 = User(userName="John")
user2 = User(name="Jane")
```

### Q48: How do you use BaseSettings for configuration?
**A:**
```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    app_name: str
    database_url: str
    debug: bool = False

    model_config = ConfigDict(env_file='.env')

settings = Settings()  # Reads from environment variables
```

### Q49: How do you load settings from .env files?
**A:**
```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file='.env',
        env_file_encoding='utf-8',
        case_sensitive=False
    )

    api_key: str
    database_url: str
```

### Q50: How do you use environment variable prefixes?
**A:**
```python
class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix='APP_')

    name: str  # Reads from APP_NAME environment variable
    port: int  # Reads from APP_PORT
```

### Q51: How do you validate on assignment?
**A:**
```python
class User(BaseModel):
    model_config = ConfigDict(validate_assignment=True)

    age: int

user = User(age=25)
user.age = "30"  # Validates and converts to int
user.age = "invalid"  # Raises ValidationError
```

### Q52: How do you use arbitrary types?
**A:**
```python
from pydantic import ConfigDict
import numpy as np

class Model(BaseModel):
    model_config = ConfigDict(arbitrary_types_allowed=True)

    data: np.ndarray
```

### Q53: How do you customize JSON encoding?
**A:**
```python
from pydantic import field_serializer

class User(BaseModel):
    created_at: datetime

    @field_serializer('created_at')
    def serialize_dt(self, dt: datetime, _info):
        return dt.isoformat()
```

### Q54: How do you exclude fields from serialization?
**A:**
```python
from pydantic import Field

class User(BaseModel):
    name: str
    password: str = Field(exclude=True)
    internal_id: int = Field(repr=False)  # Hidden from repr

user_dict = user.model_dump()  # password not included
```

### Q55: How do you use custom root types?
**A:**
```python
from pydantic import RootModel
from typing import List

class UserList(RootModel[List[User]]):
    root: List[User]

users = UserList([{"name": "John"}, {"name": "Jane"}])
```

## Advanced Features (Q56-Q75)

### Q56: How do you implement model inheritance?
**A:**
```python
class BaseUser(BaseModel):
    name: str
    email: str

class AdminUser(BaseUser):
    is_admin: bool = True
    permissions: List[str]
```

### Q57: How do you use discriminated unions?
**A:**
```python
from typing import Union, Literal
from pydantic import Field

class Cat(BaseModel):
    type: Literal['cat']
    meow: str

class Dog(BaseModel):
    type: Literal['dog']
    bark: str

class Pet(BaseModel):
    pet: Union[Cat, Dog] = Field(discriminator='type')
```

### Q58: How do you validate forward references?
**A:**
```python
from typing import Optional

class User(BaseModel):
    name: str
    friend: Optional['User'] = None

User.model_rebuild()  # Required for forward references
```

### Q59: How do you use generic models?
**A:**
```python
from typing import TypeVar, Generic

T = TypeVar('T')

class Response(BaseModel, Generic[T]):
    data: T
    message: str

# Usage
class User(BaseModel):
    name: str

response = Response[User](data=User(name="John"), message="Success")
```

### Q60: How do you create computed fields?
**A:**
```python
from pydantic import computed_field

class User(BaseModel):
    first_name: str
    last_name: str

    @computed_field
    @property
    def full_name(self) -> str:
        return f"{self.first_name} {self.last_name}"
```

### Q61: How do you use property setters?
**A:**
```python
from pydantic import field_validator

class User(BaseModel):
    _name: str

    @property
    def name(self) -> str:
        return self._name

    @name.setter
    def name(self, value: str):
        self._name = value.strip().title()
```

### Q62: How do you validate with context?
**A:**
```python
from pydantic import field_validator, ValidationInfo

class User(BaseModel):
    age: int

    @field_validator('age')
    @classmethod
    def validate_age(cls, v, info: ValidationInfo):
        if info.context and info.context.get('strict'):
            if v < 18:
                raise ValueError('Must be 18+')
        return v

# Usage
User.model_validate({'age': 15}, context={'strict': True})
```

### Q63: How do you serialize models with custom logic?
**A:**
```python
class User(BaseModel):
    name: str
    password: str

    def model_dump(self, **kwargs):
        data = super().model_dump(**kwargs)
        data.pop('password', None)  # Never serialize password
        return data
```

### Q64: How do you use BeforeValidator and AfterValidator?
**A:**
```python
from typing import Annotated
from pydantic import BeforeValidator, AfterValidator

def to_upper(v: str) -> str:
    return v.upper()

def check_length(v: str) -> str:
    assert len(v) > 3
    return v

Name = Annotated[str, BeforeValidator(to_upper), AfterValidator(check_length)]

class User(BaseModel):
    name: Name
```

### Q65: How do you validate with Annotated types?
**A:**
```python
from typing import Annotated
from pydantic import Field

PositiveInt = Annotated[int, Field(gt=0)]
Email = Annotated[str, Field(pattern=r'^[\w\.-]+@[\w\.-]+\.\w+$')]

class User(BaseModel):
    age: PositiveInt
    email: Email
```

### Q66: How do you handle recursive models?
**A:**
```python
from typing import List, Optional

class Category(BaseModel):
    name: str
    subcategories: List['Category'] = []

Category.model_rebuild()
```

### Q67: How do you use model_copy()?
**A:**
```python
user = User(name="John", age=30)
user_copy = user.model_copy()  # Shallow copy
user_deep = user.model_copy(deep=True)  # Deep copy
user_updated = user.model_copy(update={'age': 31})  # Copy with updates
```

### Q68: How do you export models to different formats?
**A:**
```python
# Dictionary
data = user.model_dump()

# JSON string
json_str = user.model_dump_json()

# JSON Schema
schema = User.model_json_schema()

# With exclusions
data = user.model_dump(exclude={'password'}, exclude_none=True)
```

### Q69: How do you handle circular references?
**A:**
```python
from typing import Optional

class User(BaseModel):
    name: str
    best_friend: Optional['User'] = None

User.model_rebuild()

# Serialization with circular refs
user1 = User(name="John")
user2 = User(name="Jane", best_friend=user1)
user1.best_friend = user2  # Creates circular reference
```

### Q70: How do you use TypeAdapter for non-model types?
**A:**
```python
from pydantic import TypeAdapter
from typing import List

adapter = TypeAdapter(List[int])
result = adapter.validate_python(['1', '2', '3'])  # [1, 2, 3]
json_result = adapter.validate_json('[1, 2, 3]')
```

### Q71: How do you validate SQL models with Pydantic?
**A:**
```python
from sqlalchemy import Column, Integer, String
from sqlalchemy.orm import declarative_base
from pydantic import ConfigDict

Base = declarative_base()

class UserDB(Base):
    __tablename__ = 'users'
    id = Column(Integer, primary_key=True)
    name = Column(String)

class UserSchema(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    name: str

# Convert SQLAlchemy model to Pydantic
db_user = UserDB(id=1, name="John")
pydantic_user = UserSchema.model_validate(db_user)
```

### Q72: How do you validate with custom error messages?
**A:**
```python
from pydantic import field_validator

class User(BaseModel):
    age: int

    @field_validator('age')
    @classmethod
    def validate_age(cls, v):
        if v < 18:
            raise ValueError('User must be at least 18 years old')
        if v > 120:
            raise ValueError('Age seems unrealistic')
        return v
```

### Q73: How do you parse from ORM objects?
**A:**
```python
class UserSchema(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    name: str

# Works with any object with attributes
class ORMUser:
    def __init__(self):
        self.id = 1
        self.name = "John"

orm_user = ORMUser()
pydantic_user = UserSchema.model_validate(orm_user)
```

### Q74: How do you handle multiple validation errors?
**A:**
```python
try:
    user = User(name=123, age="invalid", email="bad")
except ValidationError as e:
    for error in e.errors():
        print(f"Field: {error['loc']}, Error: {error['msg']}")
```

### Q75: How do you use wrap validators?
**A:**
```python
from pydantic import field_validator, ValidationInfo
from typing import Any

class User(BaseModel):
    name: str

    @field_validator('name', mode='wrap')
    @classmethod
    def validate_name(cls, v, handler, info: ValidationInfo):
        try:
            # Call default validator
            result = handler(v)
            # Add custom logic
            return result.strip().title()
        except Exception as e:
            # Handle errors
            raise ValueError(f"Invalid name: {e}")
```

## Integration & Use Cases (Q76-Q90)

### Q76: How does Pydantic integrate with FastAPI?
**A:**
```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class User(BaseModel):
    name: str
    email: str

@app.post("/users/")
async def create_user(user: User):
    # FastAPI automatically validates using Pydantic
    return user
```

### Q77: How do you validate API responses?
**A:**
```python
class UserResponse(BaseModel):
    id: int
    name: str
    created_at: datetime

@app.get("/users/{user_id}", response_model=UserResponse)
async def get_user(user_id: int):
    # Response is validated and serialized automatically
    return {"id": user_id, "name": "John", "created_at": datetime.now()}
```

### Q78: How do you use Pydantic with SQLAlchemy?
**A:**
```python
from sqlalchemy.orm import Session
from pydantic import ConfigDict

class UserCreate(BaseModel):
    name: str
    email: str

class UserInDB(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    name: str
    email: str

def create_user(db: Session, user: UserCreate):
    db_user = UserDB(**user.model_dump())
    db.add(db_user)
    db.commit()
    return UserInDB.model_validate(db_user)
```

### Q79: How do you validate environment configurations?
**A:**
```python
from pydantic_settings import BaseSettings

class DatabaseSettings(BaseSettings):
    host: str = 'localhost'
    port: int = 5432
    user: str
    password: str
    database: str

    @property
    def url(self) -> str:
        return f"postgresql://{self.user}:{self.password}@{self.host}:{self.port}/{self.database}"

db_settings = DatabaseSettings()
```

### Q80: How do you validate request headers?
**A:**
```python
from fastapi import Header
from typing import Annotated

class HeaderParams(BaseModel):
    authorization: str
    user_agent: str = Field(alias='user-agent')

@app.get("/items/")
async def read_items(headers: Annotated[HeaderParams, Header()]):
    return headers
```

### Q81: How do you validate query parameters?
**A:**
```python
from typing import Optional

class FilterParams(BaseModel):
    skip: int = 0
    limit: int = Field(default=10, le=100)
    search: Optional[str] = None

@app.get("/items/")
async def list_items(filters: FilterParams = Depends()):
    return filters
```

### Q82: How do you validate file uploads?
**A:**
```python
from fastapi import UploadFile, File
from pydantic import field_validator

class FileUpload(BaseModel):
    file: UploadFile

    @field_validator('file')
    @classmethod
    def validate_file(cls, v):
        if v.content_type not in ['image/jpeg', 'image/png']:
            raise ValueError('Only JPEG and PNG files allowed')
        return v
```

### Q83: How do you validate JSON API responses?
**A:**
```python
import requests

class APIResponse(BaseModel):
    status: str
    data: dict
    message: str

response = requests.get('https://api.example.com/data')
validated = APIResponse.model_validate_json(response.text)
```

### Q84: How do you use Pydantic with GraphQL?
**A:**
```python
class UserInput(BaseModel):
    name: str
    email: EmailStr

def create_user_resolver(info, user_input: dict):
    validated_input = UserInput.model_validate(user_input)
    # Proceed with validated data
    return validated_input
```

### Q85: How do you validate configuration files?
**A:**
```python
import yaml
from pathlib import Path

class AppConfig(BaseModel):
    app_name: str
    version: str
    database: dict
    features: List[str]

def load_config(path: Path) -> AppConfig:
    with open(path) as f:
        data = yaml.safe_load(f)
    return AppConfig.model_validate(data)
```

### Q86: How do you validate CSV data?
**A:**
```python
import csv

class CSVRow(BaseModel):
    name: str
    age: int
    email: EmailStr

def validate_csv(file_path: str):
    with open(file_path) as f:
        reader = csv.DictReader(f)
        for row in reader:
            validated = CSVRow.model_validate(row)
            yield validated
```

### Q87: How do you validate webhook payloads?
**A:**
```python
class WebhookPayload(BaseModel):
    event: str
    timestamp: datetime
    data: dict
    signature: str

    @field_validator('signature')
    @classmethod
    def verify_signature(cls, v, info: ValidationInfo):
        # Custom signature verification logic
        return v

@app.post("/webhook")
async def handle_webhook(payload: WebhookPayload):
    # Payload is validated
    return {"status": "received"}
```

### Q88: How do you validate pandas DataFrames?
**A:**
```python
import pandas as pd
from pandera import DataFrameModel, Field as PanderaField
from pydantic import BaseModel

class RowModel(BaseModel):
    name: str
    age: int
    email: EmailStr

def validate_dataframe(df: pd.DataFrame):
    for _, row in df.iterrows():
        validated = RowModel.model_validate(row.to_dict())
        yield validated
```

### Q89: How do you validate ML model inputs?
**A:**
```python
from typing import List
import numpy as np

class ModelInput(BaseModel):
    model_config = ConfigDict(arbitrary_types_allowed=True)

    features: List[float] = Field(min_length=10, max_length=10)

    @field_validator('features')
    @classmethod
    def validate_features(cls, v):
        if any(np.isnan(x) for x in v):
            raise ValueError('Features cannot contain NaN')
        return v
```

### Q90: How do you validate microservice messages?
**A:**
```python
class Message(BaseModel):
    message_id: str
    timestamp: datetime
    service: str
    payload: dict

class OrderMessage(Message):
    payload: dict  # Order-specific payload

# Validate messages between services
raw_message = queue.receive()
validated = OrderMessage.model_validate_json(raw_message)
```

## Testing & Best Practices (Q91-Q100)

### Q91: How do you test Pydantic models?
**A:**
```python
import pytest
from pydantic import ValidationError

def test_user_validation():
    # Valid data
    user = User(name="John", age=30, email="john@example.com")
    assert user.name == "John"

    # Invalid data
    with pytest.raises(ValidationError):
        User(name="John", age="invalid", email="bad")
```

### Q92: How do you test custom validators?
**A:**
```python
def test_age_validator():
    # Should accept valid age
    user = User(name="John", age=25)
    assert user.age == 25

    # Should reject negative age
    with pytest.raises(ValidationError) as exc:
        User(name="John", age=-5)
    assert 'age' in str(exc.value)
```

### Q93: How do you generate test fixtures with Pydantic?
**A:**
```python
import pytest

@pytest.fixture
def sample_user():
    return User(
        name="Test User",
        email="test@example.com",
        age=30
    )

def test_user_methods(sample_user):
    assert sample_user.name == "Test User"
```

### Q94: What are Pydantic best practices?
**A:** 1) Use strict typing, 2) Add field descriptions for documentation, 3) Use custom validators sparingly, 4) Leverage ConfigDict appropriately, 5) Separate create/update/response schemas, 6) Use BaseSettings for config, 7) Version your models, 8) Document with examples.

### Q95: How do you version Pydantic models?
**A:**
```python
class UserV1(BaseModel):
    name: str
    email: str

class UserV2(BaseModel):
    first_name: str
    last_name: str
    email: EmailStr

# Migration helper
def migrate_v1_to_v2(v1_user: UserV1) -> UserV2:
    parts = v1_user.name.split(maxsplit=1)
    return UserV2(
        first_name=parts[0],
        last_name=parts[1] if len(parts) > 1 else "",
        email=v1_user.email
    )
```

### Q96: How do you document Pydantic models?
**A:**
```python
class User(BaseModel):
    """User account model.

    Represents a user in the system with validation.
    """
    name: str = Field(description="User's full name", examples=["John Doe"])
    age: int = Field(gt=0, le=120, description="User's age in years")
    email: EmailStr = Field(description="User's email address")

# Access documentation
schema = User.model_json_schema()
```

### Q97: How do you handle deprecation in Pydantic models?
**A:**
```python
from warnings import warn

class User(BaseModel):
    name: str
    old_field: Optional[str] = Field(default=None, deprecated=True)

    @field_validator('old_field')
    @classmethod
    def warn_deprecated(cls, v):
        if v is not None:
            warn("old_field is deprecated, use new_field instead", DeprecationWarning)
        return v
```

### Q98: How do you optimize Pydantic performance?
**A:** 1) Use Pydantic v2 (Rust core), 2) Enable model_config.validate_assignment=False if not needed, 3) Use strict mode to skip coercion, 4) Cache model_json_schema(), 5) Reuse TypeAdapters, 6) Avoid deep nesting, 7) Use simpler validators.

### Q99: How do you handle large-scale validation?
**A:**
```python
from typing import Iterator

def validate_in_batches(data: list, batch_size: int = 1000) -> Iterator[User]:
    for i in range(0, len(data), batch_size):
        batch = data[i:i+batch_size]
        for item in batch:
            try:
                yield User.model_validate(item)
            except ValidationError as e:
                # Log error, continue processing
                print(f"Validation error: {e}")
```

### Q100: How do you debug Pydantic validation errors?
**A:**
```python
try:
    user = User(**data)
except ValidationError as e:
    # Detailed error inspection
    print(e.json(indent=2))

    for error in e.errors():
        print(f"Field: {error['loc']}")
        print(f"Error type: {error['type']}")
        print(f"Message: {error['msg']}")
        print(f"Input: {error.get('input')}")
```

---

## Additional Resources

- **Official Documentation**: https://docs.pydantic.dev/
- **GitHub Repository**: https://github.com/pydantic/pydantic
- **FastAPI Integration**: https://fastapi.tiangolo.com/
- **Pydantic Settings**: https://docs.pydantic.dev/latest/concepts/pydantic_settings/
- **Migration Guide (v1 to v2)**: https://docs.pydantic.dev/latest/migration/
- **Performance Tips**: https://docs.pydantic.dev/latest/concepts/performance/

---

*This comprehensive Q&A covers fundamental to advanced Pydantic concepts. Practice with real projects to master data validation and settings management in Python.*
