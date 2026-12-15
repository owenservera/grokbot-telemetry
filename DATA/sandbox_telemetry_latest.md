# sandbox_telemetry_parse — 2026-12-15 14:27:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2672750 lines=5866
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2607 |
| `process_role_sample` | 2607 |
| `store_fuse_start` | 644 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2607} |
| `chromeGpuPssKb` | {'int': 2607} |
| `chromeOtherPssKb` | {'int': 2607} |
| `chromeProcesses` | {'int': 2607} |
| `chromeProfiles` | {'int': 2607} |
| `chromeRendererMaxPssKb` | {'int': 2607} |
| `chromeRendererPssKb` | {'int': 2607} |
| `chromeRenderers` | {'int': 2607} |
| `chromeTabs` | {'int': 2607} |
| `chromeTabsProbedProfiles` | {'int': 2607} |
| `chromeUtilityPssKb` | {'int': 2607} |
| `desktopPssKb` | {'int': 2607} |
| `hostPssKb` | {'int': 2607} |
| `kind` | {'str': 2607} |
| `memAvailableKb` | {'int': 2607} |
| `memTotalKb` | {'int': 2607} |
| `otherPssKb` | {'int': 2607} |
| `processes` | {'int': 2607} |
| `pssFallbackProcesses` | {'int': 2607} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2607} |
| `boundedLogPssKb` | {'int': 2607} |
| `boxNodeOtherPssKb` | {'int': 2607} |
| `cookiePersistPssKb` | {'int': 2607} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2607} |
| `execDaemonWindowProcesses` | {'int': 2607} |
| `execDaemonWindowPssKb` | {'int': 2607} |
| `kind` | {'str': 2607} |
| `playwrightServerPssKb` | {'int': 2607} |
| `playwrightWorkerPssKb` | {'int': 2607} |
| `sandHostPssKb` | {'int': 2607} |
| `sessionSyncPssKb` | {'int': 2607} |
| `supervisorPssKb` | {'int': 2607} |
| `uaGovernorPssKb` | {'int': 2607} |
| `unrecognizedNodeProcesses` | {'int': 2607} |
| `unrecognizedNodePssKb` | {'int': 2607} |
| `webBotAuthPssKb` | {'int': 2607} |
| `windowRouterPssKb` | {'int': 2607} |
| `xfcePanelPssKb` | {'int': 2607} |
| `xvfbPssKb` | {'int': 2607} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 644} |
| `kind` | {'str': 644} |
| `source` | {'str': 644} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2607 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
