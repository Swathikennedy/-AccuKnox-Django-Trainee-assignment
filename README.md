# AccuKnox Django Trainee Assignment

Complete Django project demonstrating answers and proofs for **Topic 1: Django Signals** and **Topic 2: Custom Classes in Python**.

## Quick Setup & Run

1. **Create and activate a virtual environment (optional but recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. **Install Django:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run migrations and execute the verification command:**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   python manage.py run_tests
   ```

---

## Topic 1: Django Signals

### Question 1: Synchronous vs. Asynchronous
* **Answer:** By default, Django signals are executed **synchronously**. When a signal is triggered, Django blocks the caller and executes all connected receiver functions sequentially before returning control to the caller.
* **Proof:** In `core/signals.py`, the `post_save` receiver executes `time.sleep(3)`. When `CallerLog.objects.create()` runs in `run_tests.py`, the caller is blocked for ~3 seconds before resuming.

### Question 2: Same Thread vs. Separate Thread
* **Answer:** By default, Django signals run in the **same thread** as the caller.
* **Proof:** Both the caller (`run_tests.py`) and the signal receiver (`core/signals.py`) print `threading.get_ident()`, outputting the exact same Thread ID.

### Question 3: Same Database Transaction vs. Separate Transaction
* **Answer:** By default, Django signals run in the **same database transaction** as the caller.
* **Proof:** Inside a `transaction.atomic()` block, saving `CallerLog` triggers the signal receiver to create a `SignalLog` entry. When the caller immediately raises an exception to roll back the transaction, both `CallerLog` and `SignalLog` are rolled back (final count is `0`).

---

## Topic 2: Custom Classes in Python (`Rectangle`)

* **Implementation:** Located in `core/rectangle.py`.
* **Behavior:** Initializes with `length: int` and `width: int`, and implements `__iter__` using `yield` so iterating over an instance yields `{'length': <VALUE_OF_LENGTH>}` followed by `{'width': <VALUE_OF_WIDTH>}`.
