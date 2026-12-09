# Unreleased

* Deprecate Python 3.11

# 0.1.29

* Deprecate Python 3.10.

# 0.1.28

* Add `References: <some-uuid4>` email header, to avoid spurious message grouping (e.g. of alerts coming from different Fractal instances) in email clients.

# 0.1.27

* Improve logging.

# 0.1.26

* Expose `words_to_skip` for systemd-service logs check.
* More `ruff` formatting.

# 0.1.25

* Drop custom `streamlit` check.
* Bump `click` and `pydantic` dependencies.

# 0.1.24

* Fix logs.

# 0.1.23

* Add check of certificate expiration.

# 0.1.22

* Add retries to streamlit health check.

# 0.1.21

* Improve disk-usage check.
* Bump `psutil` to `7.2.*`
* Bump `pydantic` to `2.12.*`

# 0.1.20

* Fix bug introduced in 0.1.19.

# 0.1.19

> WARNING: Do not use this, see 0.1.20.

* Expose `general-config` and `max_log_size` value.

# 0.1.18

* Display failed checks first.

# 0.1.17

* Improve `check_mounts`, with trailing slashes and timeout.

# 0.1.16

* Add `streamlit_alive` check.
* Bump dependencies.

# 0.1.15

* Improve logging for URL-JSON check (\#50).

# 0.1.14

* Include monitoring of postgresql database (\#48).

# 0.1.13

* Include `lsof_ssh` check (\#45).

# 0.1.12

* Include instance name in report.

# 0.1.11

* Handle user/password login on `ssh_on_server` (\#39).
* Remove unit tests (\#39).
* Fix bug in grace-time logic (\#41).

# 0.1.10

* Improve `log` messages (\#38).
* Add default values for `memory_usage`, `disk_usage`, `system_load` (\#38).

# 0.1.9

* Add `ssh_on_server` to check ssh connection (\#29).
* Replace `df` with `psutil.disk_usage` (\#29).
* Remove `triggering` in favor of `success` (\#29).
* Add `service_is_active` to monitor services status (\#29).

# 0.1.8

* Drop check `file_logs` (\#28).
* Add `use_user` attribute to `service_logs` function (\#28).
* Add `checks_runtime` into summary (\#27).

# 0.1.7

* Add `include_login` option (\#23).

# 0.1.6

* Fix `service_logs` and `file_logs` (\#19).

# 0.1.5

* Add `service_logs` and `file_logs` (\#18).

# 0.1.4

* Add retries on `url_json`(\#16)

# 0.1.3

* Add filesystem check (\#14).

# 0.1.2

* Fix recipients-field issue when sending email to multiple recipients (\#12).

# 0.1.1

First version tracked in CHANGELOG.
