# sandbox_telemetry_parse — 2026-12-16 01:46:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3167975 lines=6935
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3089 |
| `process_role_sample` | 3089 |
| `store_fuse_start` | 747 |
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
| `chromeBrowserPssKb` | {'int': 3089} |
| `chromeGpuPssKb` | {'int': 3089} |
| `chromeOtherPssKb` | {'int': 3089} |
| `chromeProcesses` | {'int': 3089} |
| `chromeProfiles` | {'int': 3089} |
| `chromeRendererMaxPssKb` | {'int': 3089} |
| `chromeRendererPssKb` | {'int': 3089} |
| `chromeRenderers` | {'int': 3089} |
| `chromeTabs` | {'int': 3089} |
| `chromeTabsProbedProfiles` | {'int': 3089} |
| `chromeUtilityPssKb` | {'int': 3089} |
| `desktopPssKb` | {'int': 3089} |
| `hostPssKb` | {'int': 3089} |
| `kind` | {'str': 3089} |
| `memAvailableKb` | {'int': 3089} |
| `memTotalKb` | {'int': 3089} |
| `otherPssKb` | {'int': 3089} |
| `processes` | {'int': 3089} |
| `pssFallbackProcesses` | {'int': 3089} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3089} |
| `boundedLogPssKb` | {'int': 3089} |
| `boxNodeOtherPssKb` | {'int': 3089} |
| `cookiePersistPssKb` | {'int': 3089} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3089} |
| `execDaemonWindowProcesses` | {'int': 3089} |
| `execDaemonWindowPssKb` | {'int': 3089} |
| `kind` | {'str': 3089} |
| `playwrightServerPssKb` | {'int': 3089} |
| `playwrightWorkerPssKb` | {'int': 3089} |
| `sandHostPssKb` | {'int': 3089} |
| `sessionSyncPssKb` | {'int': 3089} |
| `supervisorPssKb` | {'int': 3089} |
| `uaGovernorPssKb` | {'int': 3089} |
| `unrecognizedNodeProcesses` | {'int': 3089} |
| `unrecognizedNodePssKb` | {'int': 3089} |
| `webBotAuthPssKb` | {'int': 3089} |
| `windowRouterPssKb` | {'int': 3089} |
| `xfcePanelPssKb` | {'int': 3089} |
| `xvfbPssKb` | {'int': 3089} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 747} |
| `kind` | {'str': 747} |
| `source` | {'str': 747} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3089 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
