# sandbox_telemetry_parse — 2026-12-16 09:10:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3482641 lines=7616
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3395 |
| `process_role_sample` | 3395 |
| `store_fuse_start` | 816 |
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
| `chromeBrowserPssKb` | {'int': 3395} |
| `chromeGpuPssKb` | {'int': 3395} |
| `chromeOtherPssKb` | {'int': 3395} |
| `chromeProcesses` | {'int': 3395} |
| `chromeProfiles` | {'int': 3395} |
| `chromeRendererMaxPssKb` | {'int': 3395} |
| `chromeRendererPssKb` | {'int': 3395} |
| `chromeRenderers` | {'int': 3395} |
| `chromeTabs` | {'int': 3395} |
| `chromeTabsProbedProfiles` | {'int': 3395} |
| `chromeUtilityPssKb` | {'int': 3395} |
| `desktopPssKb` | {'int': 3395} |
| `hostPssKb` | {'int': 3395} |
| `kind` | {'str': 3395} |
| `memAvailableKb` | {'int': 3395} |
| `memTotalKb` | {'int': 3395} |
| `otherPssKb` | {'int': 3395} |
| `processes` | {'int': 3395} |
| `pssFallbackProcesses` | {'int': 3395} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3395} |
| `boundedLogPssKb` | {'int': 3395} |
| `boxNodeOtherPssKb` | {'int': 3395} |
| `cookiePersistPssKb` | {'int': 3395} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3395} |
| `execDaemonWindowProcesses` | {'int': 3395} |
| `execDaemonWindowPssKb` | {'int': 3395} |
| `kind` | {'str': 3395} |
| `playwrightServerPssKb` | {'int': 3395} |
| `playwrightWorkerPssKb` | {'int': 3395} |
| `sandHostPssKb` | {'int': 3395} |
| `sessionSyncPssKb` | {'int': 3395} |
| `supervisorPssKb` | {'int': 3395} |
| `uaGovernorPssKb` | {'int': 3395} |
| `unrecognizedNodeProcesses` | {'int': 3395} |
| `unrecognizedNodePssKb` | {'int': 3395} |
| `webBotAuthPssKb` | {'int': 3395} |
| `windowRouterPssKb` | {'int': 3395} |
| `xfcePanelPssKb` | {'int': 3395} |
| `xvfbPssKb` | {'int': 3395} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 816} |
| `kind` | {'str': 816} |
| `source` | {'str': 816} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3395 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
