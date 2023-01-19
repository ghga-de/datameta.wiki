# Information for developers

* Logging

> `log.warning("test", {"test_key": "test_value"}) # {"message": "test"}`
> `log.warning("test", extra={"test": "test_value"}) {"message": "test", "test": "test_value"}`
> `log.warning(msg="test", extra={"test_key": "test_value"}) # {"message": "test", "test_key": "test_value"}  `
> `log.warning({"test": "test_value"}) # {"message": null, "test": "test_value"}`
