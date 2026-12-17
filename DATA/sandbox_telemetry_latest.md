# sandbox_telemetry_parse — 2026-12-17 03:42:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4327112 lines=9413
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4219 |
| `process_role_sample` | 4219 |
| `store_fuse_start` | 965 |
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
| `chromeBrowserPssKb` | {'int': 4219} |
| `chromeGpuPssKb` | {'int': 4219} |
| `chromeOtherPssKb` | {'int': 4219} |
| `chromeProcesses` | {'int': 4219} |
| `chromeProfiles` | {'int': 4219} |
| `chromeRendererMaxPssKb` | {'int': 4219} |
| `chromeRendererPssKb` | {'int': 4219} |
| `chromeRenderers` | {'int': 4219} |
| `chromeTabs` | {'int': 4219} |
| `chromeTabsProbedProfiles` | {'int': 4219} |
| `chromeUtilityPssKb` | {'int': 4219} |
| `desktopPssKb` | {'int': 4219} |
| `hostPssKb` | {'int': 4219} |
| `kind` | {'str': 4219} |
| `memAvailableKb` | {'int': 4219} |
| `memTotalKb` | {'int': 4219} |
| `otherPssKb` | {'int': 4219} |
| `processes` | {'int': 4219} |
| `pssFallbackProcesses` | {'int': 4219} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4219} |
| `boundedLogPssKb` | {'int': 4219} |
| `boxNodeOtherPssKb` | {'int': 4219} |
| `cookiePersistPssKb` | {'int': 4219} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4219} |
| `execDaemonWindowProcesses` | {'int': 4219} |
| `execDaemonWindowPssKb` | {'int': 4219} |
| `kind` | {'str': 4219} |
| `playwrightServerPssKb` | {'int': 4219} |
| `playwrightWorkerPssKb` | {'int': 4219} |
| `sandHostPssKb` | {'int': 4219} |
| `sessionSyncPssKb` | {'int': 4219} |
| `supervisorPssKb` | {'int': 4219} |
| `uaGovernorPssKb` | {'int': 4219} |
| `unrecognizedNodeProcesses` | {'int': 4219} |
| `unrecognizedNodePssKb` | {'int': 4219} |
| `webBotAuthPssKb` | {'int': 4219} |
| `windowRouterPssKb` | {'int': 4219} |
| `xfcePanelPssKb` | {'int': 4219} |
| `xvfbPssKb` | {'int': 4219} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 965} |
| `kind` | {'str': 965} |
| `source` | {'str': 965} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4219 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
