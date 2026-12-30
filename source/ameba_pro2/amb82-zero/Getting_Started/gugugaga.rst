
RST Directive Demonstration
===========================

.. contents:: Table of Contents
   :depth: 3
   :local:

Introduction
------------

This document demonstrates the visual effects of
reStructuredText (RST) directives.

Basic Formatting
----------------

This is **bold text**.

This is *italic text*.

This is ``inline code``.

This is a hyperlink: `Google <https://www.google.com>`_.

Admonitions
-----------

.. note::

   This is a note directive.

.. tip::

   This is a tip directive.

.. hint::

   This is a hint directive.

.. important::

   This is important information.

.. warning::

   This is a warning message.

.. caution::

   Be careful when performing this operation.

.. attention::

   Pay attention to this information.

.. danger::

   This is a danger message.

.. error::

   This is an error message.

.. admonition:: Custom Admonition

   This is a custom admonition box.

Content Layout
--------------

.. topic:: Topic Example

   This is a topic box.

.. sidebar:: Sidebar Example

   This is sidebar content.

This is the main document content.

.. rubric:: Rubric Example

This is content below a rubric.

.. centered:: This text is centered.

.. container:: custom-container

   This is a container.

.. compound::

   This is a compound directive.

   It can contain multiple paragraphs.

Lists
-----

.. hlist::
   :columns: 3

   * Item One
   * Item Two
   * Item Three
   * Item Four

.. list-table:: Example List Table
   :header-rows: 1
   :widths: 30 30 40

   * - Name
     - Age
     - Country
   * - Alice
     - 25
     - Singapore
   * - Bob
     - 30
     - Malaysia

Code Blocks
-----------

.. code-block:: python
   :linenos:
   :emphasize-lines: 2,3

   def hello():
       message = "Hello World"
       print(message)

.. code-block:: javascript

   function hello() {
       console.log("Hello World");
   }

.. parsed-literal::

   This is literal text with **bold formatting**.

Images
------

.. image:: images/example.png
   :width: 300px
   :alt: Example image
   :align: center

.. figure:: images/example.png
   :width: 300px
   :align: center

   Figure 1: Example figure with caption.

Mathematics
-----------

Inline equation: :math:`a^2 + b^2 = c^2`

.. math::

   E = mc^2

Tables
------

.. table:: Simple Table

   +----------+----------+
   | Name     | Score    |
   +==========+==========+
   | Alice    | 90       |
   +----------+----------+
   | Bob      | 85       |
   +----------+----------+

.. csv-table:: CSV Table
   :header: "Name", "Score"
   :widths: 30, 30

   "Alice", 90
   "Bob", 85

Quotes
------

.. epigraph::

   Knowledge is power.

   -- Francis Bacon

.. pull-quote::

   Learning is a continuous process.

.. highlights::

   This section highlights important content.

Document Structure
------------------

.. sectnum::

.. rubric:: Document Structure Example

Section One
~~~~~~~~~~~

This is section one.

Section Two
~~~~~~~~~~~

This is section two.

Version Information
-------------------

.. versionadded:: 1.0

   This feature was added in version 1.0.

.. versionchanged:: 2.0

   This feature was changed in version 2.0.

.. deprecated:: 3.0

   This feature is deprecated.

.. seealso::

   See the official Docutils documentation.

Glossary
--------

.. glossary::

   RST
      reStructuredText document format.

   Sphinx
      Documentation generation framework.

   Directive
      A special RST block instruction.

Substitutions
-------------

.. |company| replace:: OpenAI

The company name is |company|.

Unicode
-------

.. |copy| unicode:: 0xA9

Here is a copyright symbol: |copy|

Date
----

.. |date| date::

Generated on: |date| 

End of Demonstration
--------------------

This concludes the RST directive demonstration.