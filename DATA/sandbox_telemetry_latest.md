# sandbox_telemetry_parse — 2026-12-15 19:31:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2888803 lines=6336
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2817 |
| `process_role_sample` | 2817 |
| `store_fuse_start` | 692 |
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
| `chromeBrowserPssKb` | {'int': 2817} |
| `chromeGpuPssKb` | {'int': 2817} |
| `chromeOtherPssKb` | {'int': 2817} |
| `chromeProcesses` | {'int': 2817} |
| `chromeProfiles` | {'int': 2817} |
| `chromeRendererMaxPssKb` | {'int': 2817} |
| `chromeRendererPssKb` | {'int': 2817} |
| `chromeRenderers` | {'int': 2817} |
| `chromeTabs` | {'int': 2817} |
| `chromeTabsProbedProfiles` | {'int': 2817} |
| `chromeUtilityPssKb` | {'int': 2817} |
| `desktopPssKb` | {'int': 2817} |
| `hostPssKb` | {'int': 2817} |
| `kind` | {'str': 2817} |
| `memAvailableKb` | {'int': 2817} |
| `memTotalKb` | {'int': 2817} |
| `otherPssKb` | {'int': 2817} |
| `processes` | {'int': 2817} |
| `pssFallbackProcesses` | {'int': 2817} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2817} |
| `boundedLogPssKb` | {'int': 2817} |
| `boxNodeOtherPssKb` | {'int': 2817} |
| `cookiePersistPssKb` | {'int': 2817} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2817} |
| `execDaemonWindowProcesses` | {'int': 2817} |
| `execDaemonWindowPssKb` | {'int': 2817} |
| `kind` | {'str': 2817} |
| `playwrightServerPssKb` | {'int': 2817} |
| `playwrightWorkerPssKb` | {'int': 2817} |
| `sandHostPssKb` | {'int': 2817} |
| `sessionSyncPssKb` | {'int': 2817} |
| `supervisorPssKb` | {'int': 2817} |
| `uaGovernorPssKb` | {'int': 2817} |
| `unrecognizedNodeProcesses` | {'int': 2817} |
| `unrecognizedNodePssKb` | {'int': 2817} |
| `webBotAuthPssKb` | {'int': 2817} |
| `windowRouterPssKb` | {'int': 2817} |
| `xfcePanelPssKb` | {'int': 2817} |
| `xvfbPssKb` | {'int': 2817} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 692} |
| `kind` | {'str': 692} |
| `source` | {'str': 692} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2817 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
