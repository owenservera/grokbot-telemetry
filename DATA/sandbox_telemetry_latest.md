# sandbox_telemetry_parse — 2026-12-18 10:07:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5697024 lines=12356
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5556 |
| `process_role_sample` | 5556 |
| `store_fuse_start` | 1234 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 5556} |
| `chromeGpuPssKb` | {'int': 5556} |
| `chromeOtherPssKb` | {'int': 5556} |
| `chromeProcesses` | {'int': 5556} |
| `chromeProfiles` | {'int': 5556} |
| `chromeRendererMaxPssKb` | {'int': 5556} |
| `chromeRendererPssKb` | {'int': 5556} |
| `chromeRenderers` | {'int': 5556} |
| `chromeTabs` | {'int': 5556} |
| `chromeTabsProbedProfiles` | {'int': 5556} |
| `chromeUtilityPssKb` | {'int': 5556} |
| `desktopPssKb` | {'int': 5556} |
| `hostPssKb` | {'int': 5556} |
| `kind` | {'str': 5556} |
| `memAvailableKb` | {'int': 5556} |
| `memTotalKb` | {'int': 5556} |
| `otherPssKb` | {'int': 5556} |
| `processes` | {'int': 5556} |
| `pssFallbackProcesses` | {'int': 5556} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5556} |
| `boundedLogPssKb` | {'int': 5556} |
| `boxNodeOtherPssKb` | {'int': 5556} |
| `cookiePersistPssKb` | {'int': 5556} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5556} |
| `execDaemonWindowProcesses` | {'int': 5556} |
| `execDaemonWindowPssKb` | {'int': 5556} |
| `kind` | {'str': 5556} |
| `playwrightServerPssKb` | {'int': 5556} |
| `playwrightWorkerPssKb` | {'int': 5556} |
| `sandHostPssKb` | {'int': 5556} |
| `sessionSyncPssKb` | {'int': 5556} |
| `supervisorPssKb` | {'int': 5556} |
| `uaGovernorPssKb` | {'int': 5556} |
| `unrecognizedNodeProcesses` | {'int': 5556} |
| `unrecognizedNodePssKb` | {'int': 5556} |
| `webBotAuthPssKb` | {'int': 5556} |
| `windowRouterPssKb` | {'int': 5556} |
| `xfcePanelPssKb` | {'int': 5556} |
| `xvfbPssKb` | {'int': 5556} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1234} |
| `kind` | {'str': 1234} |
| `source` | {'str': 1234} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5556 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
