Below is an **introductory guide** to the **10 agents** that you can integrate into your **Crew.ai Ollama Multi-Agent System**. Each agent brings new functionality for personal organization, creativity, well-being, and home management. You’ll find:

1. A **brief description** of each agent’s purpose.  
2. A **link** to the respective section where you can see more details on **how the agent works** (its purpose, potential use cases, and a code snippet to integrate it).

---

# **Expanded Agents Overview**

## **Table of Contents**

1. [[Household Chores Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#household-chores-agent)](#household-chores-agent)  
2. [[Diet & Meal Planning Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#diet--meal-planning-agent)](#diet--meal-planning-agent)  
3. [[Vision Board Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#vision-board-agent)](#vision-board-agent)  
4. [[Language Learning Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#language-learning-agent)](#language-learning-agent)  
5. [[Book Recommendation Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#book-recommendation-agent)](#book-recommendation-agent)  
6. [[Streaming Recommendation Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#streaming-recommendation-agent)](#streaming-recommendation-agent)  
7. [[Photo Management Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#photo-management-agent)](#photo-management-agent)  
8. [[Home Inventory Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#home-inventory-agent)](#home-inventory-agent)  
9. [[Expense Report Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#expense-report-agent)](#expense-report-agent)  
10. [[Affirmation Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#affirmation-agent)](#affirmation-agent)

---

## **1. Household Chores Agent**

- **Description**: Organizes and assigns daily/weekly chores. Tracks status, due dates, and who’s responsible.  
- **Purpose**: Keeps your household running smoothly without forgetting important tasks.  
- **Learn More**: [[Jump to Household Chores Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#household-chores-agent)](#household-chores-agent)

---

## **2. Diet & Meal Planning Agent**

- **Description**: Generates weekly meal plans, stores recipes, and helps you track dietary preferences.  
- **Purpose**: Simplifies cooking decisions, ensuring varied and healthy meals throughout the week.  
- **Learn More**: [[Jump to Diet & Meal Planning Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#diet--meal-planning-agent)](#diet--meal-planning-agent)

---

## **3. Vision Board Agent**

- **Description**: Creates and manages “vision boards” to visualize life goals or inspirations.  
- **Purpose**: Helps maintain motivation by collecting images, quotes, and affirmations in one place.  
- **Learn More**: [[Jump to Vision Board Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#vision-board-agent)](#vision-board-agent)

---

## **4. Language Learning Agent**

- **Description**: Offers random vocabulary words, flashcard creation, and simple translations for select languages.  
- **Purpose**: Encourages incremental learning and practice of a new language.  
- **Learn More**: [[Jump to Language Learning Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#language-learning-agent)](#language-learning-agent)

---

## **5. Book Recommendation Agent**

- **Description**: Suggests books by genre, allows you to rate them, and stores your reading preferences.  
- **Purpose**: Helps discover new favorites and keep track of your personal “to-read” or “have-read” list.  
- **Learn More**: [[Jump to Book Recommendation Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#book-recommendation-agent)](#book-recommendation-agent)

---

## **6. Streaming Recommendation Agent**

- **Description**: Proposes TV shows or movies from various streaming platforms (e.g., Netflix, Disney+, etc.) based on genre.  
- **Purpose**: Makes entertainment choices easier and more varied.  
- **Learn More**: [[Jump to Streaming Recommendation Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#streaming-recommendation-agent)](#streaming-recommendation-agent)

---

## **7. Photo Management Agent**

- **Description**: Organizes photos by tags, date, or event name, with quick search functionality.  
- **Purpose**: Prevents your personal photo collection from becoming an unmanageable mess.  
- **Learn More**: [[Jump to Photo Management Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#photo-management-agent)](#photo-management-agent)

---

## **8. Home Inventory Agent**

- **Description**: Tracks home items (electronics, furniture, etc.) along with purchase dates, warranty info, or storage location.  
- **Purpose**: Makes it easy to find items or reference essential info like warranty expirations.  
- **Learn More**: [[Jump to Home Inventory Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#home-inventory-agent)](#home-inventory-agent)

---

## **9. Expense Report Agent**

- **Description**: Logs expenses by category and date, producing simple monthly or overall summaries.  
- **Purpose**: Helps keep finances in check, offering a lightweight budgeting tool.  
- **Learn More**: [[Jump to Expense Report Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#expense-report-agent)](#expense-report-agent)

---

## **10. Affirmation Agent**

- **Description**: Provides uplifting messages or positive statements to boost confidence and mood.  
- **Purpose**: Delivers quick emotional support and motivation during a busy day.  
- **Learn More**: [[Jump to Affirmation Agent](https://github.com/curlyphries/Crew.AI-Ollama-Multi-Agent-System/wiki/_new#affirmation-agent)](#affirmation-agent)

---

# **Agent Details & Code Snippets**

Below are the deeper explanations, use cases, and implementation details (including the **Crew.ai**-compatible code) for each of the 10 agents.

---

## **Household Chores Agent**

- **Purpose & Use Cases**:  
  - Assigns household tasks (laundry, cleaning, dishes) to family members or roommates.  
  - Tracks due dates and completion statuses.  
  - Ensures no chore is forgotten.

<details>
<summary><strong>Implementation (Code Snippet)</strong></summary>

```python
from datetime import datetime

class HouseholdChoresAgent:
    def __init__(self):
        self.chores = {}

    def can_handle(self, query: str) -> bool:
        keywords = ["chore", "household", "cleaning", "laundry", "dishes", "assign chore"]
        return any(keyword in query.lower() for keyword in keywords)

    def handle_query(self, query: str, session: dict) -> (str, dict):
        lower_query = query.lower()
        response = ""
        try:
            if "add chore" in lower_query:
                # Add chore logic...
                # ...
                pass
            elif "list chores" in lower_query:
                # List chores logic...
                pass
            elif "complete chore" in lower_query:
                # Mark chore complete logic...
                pass
            else:
                response = (
                    "Household Chores Agent can add chores, list chores, and mark chores as complete.\n"
                    "Examples:\n"
                    "- Add chore 'Laundry' assigned to Alice due 2025-06-10\n"
                    "- List chores\n"
                    "- Complete chore 'Laundry'"
                )
        except Exception as e:
            response = f"Error handling household chores: {e}"

        session.setdefault("household_chores_agent", {}).update(self.chores)
        return response, session
```
</details>

---

## **Diet & Meal Planning Agent**

- **Purpose & Use Cases**:  
  - Generates a weekly meal plan with breakfast, lunch, and dinner suggestions.  
  - Adds or modifies meals for specific days.  
  - Great for those who want to maintain a structured, healthy diet.

<details>
<summary><strong>Implementation (Code Snippet)</strong></summary>

```python
import random
from datetime import datetime

class DietMealPlanningAgent:
    def __init__(self):
        self.weekly_plan = {
            "monday": [],
            "tuesday": [],
            # ...
        }
        self.sample_recipes = {
            "breakfast": [...],
            "lunch": [...],
            "dinner": [...]
        }

    def can_handle(self, query: str) -> bool:
        keywords = ["meal plan", "diet", "recipes", "menu", "what to eat", "cook"]
        return any(keyword in query.lower() for keyword in keywords)

    def handle_query(self, query: str, session: dict) -> (str, dict):
        # Implementation...
        pass
```
</details>

---

## **Vision Board Agent**

- **Purpose & Use Cases**:  
  - Creates a digital “vision board” for goals, dreams, and inspirations.  
  - Supports adding images/URLs and text notes for visual motivation.  
  - Encourages consistent focus on personal aspirations.

<details>
<summary><strong>Implementation (Code Snippet)</strong></summary>

```python
from datetime import datetime

class VisionBoardAgent:
    def __init__(self):
        self.vision_boards = {}

    def can_handle(self, query: str) -> bool:
        keywords = ["vision board", "dream board", "inspiration", "goals", "visualize"]
        return any(keyword in query.lower() for keyword in keywords)

    def handle_query(self, query: str, session: dict) -> (str, dict):
        # Implementation...
        pass
```
</details>

---

## **Language Learning Agent**

- **Purpose & Use Cases**:  
  - Teaches random vocabulary from a chosen language (Spanish, French, etc.).  
  - Supports flashcard creation and simple translation for known words.  
  - Great for daily practice or brushing up on key phrases.

<details>
<summary><strong>Implementation (Code Snippet)</strong></summary>

```python
import random
from datetime import datetime

class LanguageLearningAgent:
    def __init__(self):
        self.language_cards = {
            "spanish": {"hello": "hola", ...},
            "french": {"hello": "bonjour", ...}
        }

    def can_handle(self, query: str) -> bool:
        keywords = ["learn language", "translate", "flashcards", "vocabulary", "spanish", "french"]
        return any(keyword in query.lower() for keyword in keywords)

    def handle_query(self, query: str, session: dict) -> (str, dict):
        # Implementation...
        pass
```
</details>

---

## **Book Recommendation Agent**

- **Purpose & Use Cases**:  
  - Suggests books by genre (fantasy, sci-fi, romance, etc.)  
  - Lets you rate books to create a personalized “read/want-to-read” list.  
  - Ideal for discovering new reads and tracking your favorite authors.

<details>
<summary><strong>Implementation (Code Snippet)</strong></summary>

```python
import random
from datetime import datetime

class BookRecommendationAgent:
    def __init__(self):
        self.books_by_genre = {
            "fantasy": [...],
            "sci-fi": [...],
            # ...
        }
        self.ratings = {}

    def can_handle(self, query: str) -> bool:
        keywords = ["recommend book", "book recommendation", "reading list", "genre", "novel", "read next"]
        return any(keyword in query.lower() for keyword in keywords)

    def handle_query(self, query: str, session: dict) -> (str, dict):
        # Implementation...
        pass
```
</details>

---

## **Streaming Recommendation Agent**

- **Purpose & Use Cases**:  
  - Suggests TV shows or movies on platforms like Netflix, Disney+, and Prime Video.  
  - Provides random picks in a chosen genre (comedy, drama, etc.).  
  - Great for deciding “what to watch tonight.”

<details>
<summary><strong>Implementation (Code Snippet)</strong></summary>

```python
import random
from datetime import datetime

class StreamingRecommendationAgent:
    def __init__(self):
        self.stream_data = {
            "netflix": {...},
            "prime video": {...},
            "disney+": {...}
        }

    def can_handle(self, query: str) -> bool:
        keywords = ["streaming", "netflix", "prime video", "disney+", "show me a show", "recommend a movie"]
        return any(keyword in query.lower() for keyword in keywords)

    def handle_query(self, query: str, session: dict) -> (str, dict):
        # Implementation...
        pass
```
</details>

---

## **Photo Management Agent**

- **Purpose & Use Cases**:  
  - Lets you tag and store photos by date, event, or custom keywords.  
  - Quickly find or list images that match a certain tag.  
  - Ideal for staying organized with personal photo collections.

<details>
<summary><strong>Implementation (Code Snippet)</strong></summary>

```python
import os
from datetime import datetime

class PhotoManagementAgent:
    def __init__(self):
        self.photos = {}

    def can_handle(self, query: str) -> bool:
        keywords = ["photo", "gallery", "tag photo", "search photos", "organize photos"]
        return any(keyword in query.lower() for keyword in keywords)

    def handle_query(self, query: str, session: dict) -> (str, dict):
        # Implementation...
        pass
```
</details>

---

## **Home Inventory Agent**

- **Purpose & Use Cases**:  
  - Logs important items around the house (electronics, furniture, etc.)  
  - Tracks purchase dates, warranties, and item locations.  
  - Useful for referencing details when replacing or servicing items.

<details>
<summary><strong>Implementation (Code Snippet)</strong></summary>

```python
from datetime import datetime

class HomeInventoryAgent:
    def __init__(self):
        self.inventory = {}

    def can_handle(self, query: str) -> bool:
        keywords = ["inventory", "home item", "warranty", "where is", "track item"]
        return any(keyword in query.lower() for keyword in keywords)

    def handle_query(self, query: str, session: dict) -> (str, dict):
        # Implementation...
        pass
```
</details>

---

## **Expense Report Agent**

- **Purpose & Use Cases**:  
  - Records expenses by category (groceries, transport, etc.) and date.  
  - Summarizes monthly or all-time spending.  
  - Great for budgeting or quick cost overviews.

<details>
<summary><strong>Implementation (Code Snippet)</strong></summary>

```python
import math
from datetime import datetime

class ExpenseReportAgent:
    def __init__(self):
        self.expenses = {}

    def can_handle(self, query: str) -> bool:
        keywords = ["expense", "report", "spend", "spent", "reimburse", "budget"]
        return any(keyword in query.lower() for keyword in keywords)

    def handle_query(self, query: str, session: dict) -> (str, dict):
        # Implementation...
        pass
```
</details>

---

## **Affirmation Agent**

- **Purpose & Use Cases**:  
  - Delivers positive statements or “mantras” for stress relief and confidence.  
  - Perfect for a quick emotional pick-me-up or daily routine.  

<details>
<summary><strong>Implementation (Code Snippet)</strong></summary>

```python
import random
from datetime import datetime

class AffirmationAgent:
    def __init__(self):
        self.affirmations = [
            "You are capable of amazing things.",
            "You have the power to create change.",
            # ...
        ]

    def can_handle(self, query: str) -> bool:
        keywords = ["affirmation", "positive", "encourage me", "feel better", "self esteem"]
        return any(keyword in query.lower() for keyword in keywords)

    def handle_query(self, query: str, session: dict) -> (str, dict):
        # Implementation...
        pass
```
</details>

---

# **Wrapping Up**

With these agents, your **Crew.ai Ollama Multi-Agent System** gains even more versatility—covering household chores, meal planning, personal inspiration, language practice, entertainment recommendations, photo organization, home inventory, finances, and daily affirmations.

1. Pick and choose **which agents** you want to enable in `multi_agent_config.yaml`.  
2. Add their **imports** and **instantiations** to your **AgentManager**.  
3. Interact via your standard **POST /agent** API route, sending queries like, “Add chore ‘Laundry’ assigned to Bob,” or “Teach me some Spanish.”

**Enjoy building your enhanced personal assistant system!** Feel free to modify the code, add features, or adapt these agents to suit your specific needs.