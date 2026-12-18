# sandbox_telemetry_parse — 2026-12-18 10:55:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5737632 lines=12440
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5596 |
| `process_role_sample` | 5596 |
| `store_fuse_start` | 1238 |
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
| `chromeBrowserPssKb` | {'int': 5596} |
| `chromeGpuPssKb` | {'int': 5596} |
| `chromeOtherPssKb` | {'int': 5596} |
| `chromeProcesses` | {'int': 5596} |
| `chromeProfiles` | {'int': 5596} |
| `chromeRendererMaxPssKb` | {'int': 5596} |
| `chromeRendererPssKb` | {'int': 5596} |
| `chromeRenderers` | {'int': 5596} |
| `chromeTabs` | {'int': 5596} |
| `chromeTabsProbedProfiles` | {'int': 5596} |
| `chromeUtilityPssKb` | {'int': 5596} |
| `desktopPssKb` | {'int': 5596} |
| `hostPssKb` | {'int': 5596} |
| `kind` | {'str': 5596} |
| `memAvailableKb` | {'int': 5596} |
| `memTotalKb` | {'int': 5596} |
| `otherPssKb` | {'int': 5596} |
| `processes` | {'int': 5596} |
| `pssFallbackProcesses` | {'int': 5596} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5596} |
| `boundedLogPssKb` | {'int': 5596} |
| `boxNodeOtherPssKb` | {'int': 5596} |
| `cookiePersistPssKb` | {'int': 5596} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5596} |
| `execDaemonWindowProcesses` | {'int': 5596} |
| `execDaemonWindowPssKb` | {'int': 5596} |
| `kind` | {'str': 5596} |
| `playwrightServerPssKb` | {'int': 5596} |
| `playwrightWorkerPssKb` | {'int': 5596} |
| `sandHostPssKb` | {'int': 5596} |
| `sessionSyncPssKb` | {'int': 5596} |
| `supervisorPssKb` | {'int': 5596} |
| `uaGovernorPssKb` | {'int': 5596} |
| `unrecognizedNodeProcesses` | {'int': 5596} |
| `unrecognizedNodePssKb` | {'int': 5596} |
| `webBotAuthPssKb` | {'int': 5596} |
| `windowRouterPssKb` | {'int': 5596} |
| `xfcePanelPssKb` | {'int': 5596} |
| `xvfbPssKb` | {'int': 5596} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1238} |
| `kind` | {'str': 1238} |
| `source` | {'str': 1238} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5596 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
