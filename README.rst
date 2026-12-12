lfs-postal
==========

``lfs-postal`` has been renamed to
`django-address-formats <https://pypi.org/project/django-address-formats/>`_.

This release (1.1.0) contains no code. It only depends on
``django-address-formats``, so installing or upgrading ``lfs-postal`` installs
the renamed package, which provides the same ``postal`` app.

Please replace ``lfs-postal`` with ``django-address-formats`` in your
requirements. Nothing in your settings changes: ``INSTALLED_APPS`` still lists
``"postal"``. No further releases of ``lfs-postal`` are planned.

Both packages contain the same ``postal`` files. With pip, uninstall
``lfs-postal`` before installing ``django-address-formats``::

    pip uninstall lfs-postal
    pip install django-address-formats

Otherwise pip deletes the ``postal`` app when it removes ``lfs-postal`` (also
when it upgrades ``lfs-postal`` 1.0.0 to this release). If that happened, run
``pip install --force-reinstall --no-deps django-address-formats``. uv handles
the switch without these steps.
