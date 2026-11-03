<p align="center">
  <a href="https://flezha.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/flezha/.github/main/profile/assets/flezha-logo-white.svg">
      <img src="https://raw.githubusercontent.com/flezha/.github/main/profile/assets/flezha-logo-dark.svg" alt="Flezha" width="240">
    </picture>
  </a>
</p>

<h3 align="center">A durable runtime for streams, workflows and agents, in your language.</h3>

<p align="center">
  <a href="https://flezha.com">Website</a> ·
  <a href="https://docs.flezha.com/up_and_running.html">Get started</a> ·
  <a href="https://docs.flezha.com">Docs</a> ·
  <a href="https://flezha.com/console">Console</a> ·
  <a href="https://hub.docker.com/r/flezha/flezha">Docker Hub</a>
</p>

<p align="center">
  <a href="https://github.com/flezha/flezha/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MPL--2.0%20%C2%B7%20Apache--2.0-6D34E1" alt="License: MPL-2.0 and Apache-2.0"></a>
  <a href="https://hub.docker.com/r/flezha/flezha"><img src="https://img.shields.io/docker/v/flezha/flezha?sort=semver&label=docker&color=6D34E1" alt="Docker image version"></a>
  <a href="https://hub.docker.com/r/flezha/flezha"><img src="https://img.shields.io/docker/pulls/flezha/flezha?color=6D34E1" alt="Docker pulls"></a>
</p>

---

<img align="right" width="240" src="https://raw.githubusercontent.com/flezha/.github/main/profile/assets/flezha-badger.png" alt="">

**Write the logic. Flezha keeps it running.**

Flezha is an open-source, self-hosted runtime for data processing, stateless or stateful. Your code runs as *relays*: small workers that pass each message through steps you write, in the language you already use. Flezha places them on one machine or many, writes their state to disk, and when a process or a machine dies, starts them elsewhere from where they stopped.

- **Durable by default.** Every state change is on disk as it happens, so a restart resumes.
- **Effectively-once, when you ask.** At-least-once by default; opt a relay in and replays dedupe at the sink.
- **Self-healing.** A control loop rebinds relays, retries failures and parks the rest.
- **Hot-swappable plugins.** Add, swap or remove a source or sink while its relay runs.
- **One box to a cluster.** A relay splits into partitions, placed across the machines you give it.
- **Ready for AI assistants.** `flz mcp` turns every operation into a tool for Claude Code, Cursor or Codex.

## Try it

```sh
docker pull flezha/flezha
```

Then follow [Up and running](https://docs.flezha.com/up_and_running.html): a controller, a runner of your own and an echo relay, end to end. Here is the echo in Python:

```python
import flezha

@flezha.tasklet(name="echo")
class Echo:
    def run(self, value: str, ctx: flezha.Ctx[None, str]) -> None:
        ctx.emit(f"echo: {value}")

@flezha.relay("echo")
def echo_relay(c: flezha.Channels) -> None:
    c.input("in", codec="text").into(Echo).output("out")
```

## SDKs

| Language | Install | Package | Source |
| :-- | :-- | :-- | :-- |
| Java | `com.flezha:flezha-sdk` | [![Maven Central](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Frepo1.maven.org%2Fmaven2%2Fcom%2Fflezha%2Fflezha-sdk%2Fmaven-metadata.xml&label=maven&color=6D34E1)](https://central.sonatype.com/artifact/com.flezha/flezha-sdk) | [flezha_java_sdk](https://github.com/flezha/flezha_java_sdk) |
| Rust | `cargo add flezha_runner` | [![crates.io](https://img.shields.io/crates/v/flezha_runner?color=6D34E1)](https://crates.io/crates/flezha_runner) | [flezha_rust_sdk](https://github.com/flezha/flezha_rust_sdk) |
| Node | `npm install @flezha/sdk` | [![npm](https://img.shields.io/npm/v/@flezha/sdk?color=6D34E1)](https://www.npmjs.com/package/@flezha/sdk) | [flezha_node_sdk](https://github.com/flezha/flezha_node_sdk) |
| Python | `pip install flezha` | [![PyPI](https://img.shields.io/pypi/v/flezha?color=6D34E1)](https://pypi.org/project/flezha/) | [flezha_python_sdk](https://github.com/flezha/flezha_python_sdk) |
| Ruby | `gem install flezha` | [![RubyGems](https://img.shields.io/gem/v/flezha?color=6D34E1)](https://rubygems.org/gems/flezha) | [flezha_ruby_sdk](https://github.com/flezha/flezha_ruby_sdk) |
| PHP | `composer require flezha/sdk` | [![Packagist](https://img.shields.io/packagist/v/flezha/sdk?color=6D34E1)](https://packagist.org/packages/flezha/sdk) | [flezha_php_sdk](https://github.com/flezha/flezha_php_sdk) |
| Elixir | `{:flezha_sdk, "~> 0.1"}` | [![Hex](https://img.shields.io/hexpm/v/flezha_sdk?color=6D34E1)](https://hex.pm/packages/flezha_sdk) | [flezha_elixir_sdk](https://github.com/flezha/flezha_elixir_sdk) |
| Go | `go get github.com/flezha/flezha_go_sdk` | [![Go](https://img.shields.io/github/v/tag/flezha/flezha_go_sdk?label=go&color=6D34E1)](https://pkg.go.dev/github.com/flezha/flezha_go_sdk) | [flezha_go_sdk](https://github.com/flezha/flezha_go_sdk) |

## Repositories

| Repository | What it is |
| :-- | :-- |
| [**flezha**](https://github.com/flezha/flezha) | The controller, the `flz` command line and the docs |
| [**flezha_console**](https://github.com/flezha/flezha_console) | The web console for operating a Flezha cluster |
| [flezha_http_plugin](https://github.com/flezha/flezha_http_plugin) | Serve a relay over HTTP, with server-sent event streams |
| [flezha_kafka_plugin](https://github.com/flezha/flezha_kafka_plugin) | Consume from and produce to Kafka topics |
| [flezha_postgres_cdc_plugin](https://github.com/flezha/flezha_postgres_cdc_plugin) | Stream a Postgres database's row changes through logical replication |
| [flezha_rabbitmq_plugin](https://github.com/flezha/flezha_rabbitmq_plugin) | Consume from RabbitMQ queues and publish to exchanges |
| [flezha_testnet](https://github.com/flezha/flezha_testnet) | A fake exchange streaming trades and order books, to watch relays work on market data |
| [flezha_stylebook](https://github.com/flezha/flezha_stylebook) | Design tokens, styles and components shared by the Flezha sites and console |

<sub>Flezha is open source: the controller and the console under the [Mozilla Public License 2.0](https://github.com/flezha/flezha/blob/main/LICENSE), the SDKs and plugins under the Apache License 2.0.</sub>
