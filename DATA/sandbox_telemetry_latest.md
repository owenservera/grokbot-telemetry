# sandbox_telemetry_parse — 2026-12-17 01:39:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4238727 lines=9222
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4133 |
| `process_role_sample` | 4133 |
| `store_fuse_start` | 946 |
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
| `chromeBrowserPssKb` | {'int': 4133} |
| `chromeGpuPssKb` | {'int': 4133} |
| `chromeOtherPssKb` | {'int': 4133} |
| `chromeProcesses` | {'int': 4133} |
| `chromeProfiles` | {'int': 4133} |
| `chromeRendererMaxPssKb` | {'int': 4133} |
| `chromeRendererPssKb` | {'int': 4133} |
| `chromeRenderers` | {'int': 4133} |
| `chromeTabs` | {'int': 4133} |
| `chromeTabsProbedProfiles` | {'int': 4133} |
| `chromeUtilityPssKb` | {'int': 4133} |
| `desktopPssKb` | {'int': 4133} |
| `hostPssKb` | {'int': 4133} |
| `kind` | {'str': 4133} |
| `memAvailableKb` | {'int': 4133} |
| `memTotalKb` | {'int': 4133} |
| `otherPssKb` | {'int': 4133} |
| `processes` | {'int': 4133} |
| `pssFallbackProcesses` | {'int': 4133} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4133} |
| `boundedLogPssKb` | {'int': 4133} |
| `boxNodeOtherPssKb` | {'int': 4133} |
| `cookiePersistPssKb` | {'int': 4133} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4133} |
| `execDaemonWindowProcesses` | {'int': 4133} |
| `execDaemonWindowPssKb` | {'int': 4133} |
| `kind` | {'str': 4133} |
| `playwrightServerPssKb` | {'int': 4133} |
| `playwrightWorkerPssKb` | {'int': 4133} |
| `sandHostPssKb` | {'int': 4133} |
| `sessionSyncPssKb` | {'int': 4133} |
| `supervisorPssKb` | {'int': 4133} |
| `uaGovernorPssKb` | {'int': 4133} |
| `unrecognizedNodeProcesses` | {'int': 4133} |
| `unrecognizedNodePssKb` | {'int': 4133} |
| `webBotAuthPssKb` | {'int': 4133} |
| `windowRouterPssKb` | {'int': 4133} |
| `xfcePanelPssKb` | {'int': 4133} |
| `xvfbPssKb` | {'int': 4133} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 946} |
| `kind` | {'str': 946} |
| `source` | {'str': 946} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4133 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
