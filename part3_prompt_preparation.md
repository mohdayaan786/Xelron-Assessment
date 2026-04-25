# Part 3: Prompt Preparation

**Selected PR:** PR #3568 (Refactor AlbumInfo and TrackInfo to "bags of tags")

### 3.1.1 Repository Context
The `beets` repository is a powerful, highly configurable command-line media library management system designed specifically for music enthusiasts. It is strictly Python-based and revolves around a local SQLite database that catalogs a user's music collection. The core feature of beets is its highly accurate autotagger, which fingerprints audio files and fetches metadata from extensive online databases like MusicBrainz and Discogs. 

The intended users are audiophiles, DJs, and music collectors who require meticulous organization, consistent metadata, and automated file renaming based on complex user-defined rules. The problem domain it addresses is digital asset management—specifically, curing the chaos of unorganized, poorly tagged music folders by providing a deterministic, plugin-extensible framework for metadata correction and file organization. It embraces a philosophy of user control, allowing for intricate scripting and custom path formats, ensuring the software adapts to the user's specific workflow rather than forcing a rigid structure upon them.

### 3.1.2 Pull Request Description
This PR introduces a fundamental architectural shift in how metadata is handled during the autotagging process. Previously, the `AlbumInfo` and `TrackInfo` classes (which temporarily hold metadata scraped from external sources before saving to the database) had rigidly defined fields. Every time a new metadata tag (like `performer`, `lyricist`, or `arranger`) was supported, developers had to manually add plumbing across multiple files. 

This PR changes these classes into dynamic "bags of tags"—essentially flexible, dictionary-like objects. These changes are necessary to eliminate the constant maintenance burden of adding per-field boilerplate code. The previous behavior required explicit getters/setters for every supported tag; the new behavior blindly copies any provided metadata from the `Info` object directly to the database model object, making the system entirely agnostic to whether a tag is standard or custom. By shifting to a dynamic property model, the software becomes inherently future-proofed against new metadata standards, significantly lowering the barrier to entry for community contributors.

### 3.1.3 Acceptance Criteria
✓ When instantiating `AlbumInfo` or `TrackInfo` with arbitrary, undeclared kwargs (e.g., `TrackInfo(title="A", custom_tag="B")`), the system should store all passed values without raising an `AttributeError`.
✓ The implementation should handle the transfer of data by dynamically mapping the keys of the `Info` object to the corresponding fields of the database `Item` model.
✓ When a plugin scrapes a non-standard metadata field, the autotagger should successfully persist it to the SQLite database as a flexible attribute.
✓ The system should maintain backward compatibility, ensuring existing plugins that instantiate `TrackInfo` with legacy positional arguments continue to function correctly.
✓ When an `Info` object contains a key that explicitly conflicts with a reserved database method or system property, the system should safely ignore or sanitize the key to prevent overriding core logic.

### 3.1.4 Edge Cases
* **Type Mismatches:** Scraped metadata might return unexpected types (e.g., a list of strings instead of a single string for a tag). The model should handle serialization or type casting gracefully.
* **Reserved Keywords:** A metadata source might provide a tag named `id`, `path`, or `add`, which could conflict with internal SQLite primary keys or SQLAlchemy/peewee-style ORM methods.
* **Missing Core Attributes:** While the object is a flexible "bag of tags," certain core attributes like `title` or `track_id` are strictly required for the autotagger's distance/similarity calculations. The models must ensure these remain validated.

### 3.1.5 Initial Prompt
You are an expert Python developer contributing to the `beets` repository, a command-line music library manager heavily reliant on an SQLite database and an extensive plugin ecosystem. Your task is to refactor the `AlbumInfo` and `TrackInfo` classes located in `beets.autotag.hooks` to behave as dynamic "bags of tags" rather than rigidly defined data structures.

Currently, these classes require explicit, hardcoded attribute definitions for every metadata field (like `artist`, `album`, `year`). We want to eliminate this extensive boilerplate. The goal is to ensure that any arbitrary metadata field fetched from sources like MusicBrainz can be passed into these classes and seamlessly copied to the database model without requiring developers to update the class definitions.

**Instructions:**
1. **Class Refactoring:** Refactor `TrackInfo` and `AlbumInfo` to inherit from a flexible base class or utilize Python's magic methods (`__getattr__` and `__setattr__`, or `**kwargs` in the `__init__` method) so they can accept any arbitrary metadata fields dynamically.
2. **Core Validation:** Ensure that core required fields (such as `title` and `track_id` for tracks, or `album` and `album_id` for albums) are still strictly validated during instantiation. The objects must not be allowed to instantiate if these critical identifiers are missing.
3. **Dynamic Mapping:** Update the mapping logic in `beets.autotag.match` (or the relevant autotagger pipeline components) to blindly copy data from the `Info` objects to the database `Item` and `Album` models. The logic should iterate through all available keys on the `Info` object and dynamically apply them to the database model.
4. **Edge Case Handling (Crucial):** Implement a robust safeguard against reserved database keywords. If the incoming scraped metadata contains keys that collide with system properties (like `id`, `path`, `database`, or ORM-specific methods), these must be sanitized, skipped, or safely ignored so they do not overwrite internal model logic or cause runtime exceptions. Handle potential type mismatches gracefully.
5. **Testing Requirements:** Write pytest-compatible unit tests demonstrating that an arbitrary, non-standard tag (e.g., `guest_musician="Jane Doe"`) can be passed into `TrackInfo`, stored dynamically, and successfully copied to a mock database `Item`. Ensure existing tests using standard instantiation remain completely unbroken to guarantee backward compatibility for external plugins.

Please provide the updated Python code for the `Info` classes and the updated mapping function, ensuring adherence to PEP 8 standards and the existing architectural style of the repository.

---

## Integrity Declaration

I declare that all written content in this assessment is my own work, created without the use of AI language models or automated writing tools. All technical analysis and documentation reflects my personal understanding and has been written in my own words.