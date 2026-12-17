# sandbox_telemetry_parse — 2026-12-17 06:12:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4442164 lines=9661
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4331 |
| `process_role_sample` | 4331 |
| `store_fuse_start` | 989 |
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
| `chromeBrowserPssKb` | {'int': 4331} |
| `chromeGpuPssKb` | {'int': 4331} |
| `chromeOtherPssKb` | {'int': 4331} |
| `chromeProcesses` | {'int': 4331} |
| `chromeProfiles` | {'int': 4331} |
| `chromeRendererMaxPssKb` | {'int': 4331} |
| `chromeRendererPssKb` | {'int': 4331} |
| `chromeRenderers` | {'int': 4331} |
| `chromeTabs` | {'int': 4331} |
| `chromeTabsProbedProfiles` | {'int': 4331} |
| `chromeUtilityPssKb` | {'int': 4331} |
| `desktopPssKb` | {'int': 4331} |
| `hostPssKb` | {'int': 4331} |
| `kind` | {'str': 4331} |
| `memAvailableKb` | {'int': 4331} |
| `memTotalKb` | {'int': 4331} |
| `otherPssKb` | {'int': 4331} |
| `processes` | {'int': 4331} |
| `pssFallbackProcesses` | {'int': 4331} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4331} |
| `boundedLogPssKb` | {'int': 4331} |
| `boxNodeOtherPssKb` | {'int': 4331} |
| `cookiePersistPssKb` | {'int': 4331} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4331} |
| `execDaemonWindowProcesses` | {'int': 4331} |
| `execDaemonWindowPssKb` | {'int': 4331} |
| `kind` | {'str': 4331} |
| `playwrightServerPssKb` | {'int': 4331} |
| `playwrightWorkerPssKb` | {'int': 4331} |
| `sandHostPssKb` | {'int': 4331} |
| `sessionSyncPssKb` | {'int': 4331} |
| `supervisorPssKb` | {'int': 4331} |
| `uaGovernorPssKb` | {'int': 4331} |
| `unrecognizedNodeProcesses` | {'int': 4331} |
| `unrecognizedNodePssKb` | {'int': 4331} |
| `webBotAuthPssKb` | {'int': 4331} |
| `windowRouterPssKb` | {'int': 4331} |
| `xfcePanelPssKb` | {'int': 4331} |
| `xvfbPssKb` | {'int': 4331} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 989} |
| `kind` | {'str': 989} |
| `source` | {'str': 989} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4331 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
