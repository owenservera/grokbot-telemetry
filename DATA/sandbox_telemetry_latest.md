# sandbox_telemetry_parse — 2026-12-16 01:11:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3145279 lines=6885
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3067 |
| `process_role_sample` | 3067 |
| `store_fuse_start` | 741 |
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
| `chromeBrowserPssKb` | {'int': 3067} |
| `chromeGpuPssKb` | {'int': 3067} |
| `chromeOtherPssKb` | {'int': 3067} |
| `chromeProcesses` | {'int': 3067} |
| `chromeProfiles` | {'int': 3067} |
| `chromeRendererMaxPssKb` | {'int': 3067} |
| `chromeRendererPssKb` | {'int': 3067} |
| `chromeRenderers` | {'int': 3067} |
| `chromeTabs` | {'int': 3067} |
| `chromeTabsProbedProfiles` | {'int': 3067} |
| `chromeUtilityPssKb` | {'int': 3067} |
| `desktopPssKb` | {'int': 3067} |
| `hostPssKb` | {'int': 3067} |
| `kind` | {'str': 3067} |
| `memAvailableKb` | {'int': 3067} |
| `memTotalKb` | {'int': 3067} |
| `otherPssKb` | {'int': 3067} |
| `processes` | {'int': 3067} |
| `pssFallbackProcesses` | {'int': 3067} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3067} |
| `boundedLogPssKb` | {'int': 3067} |
| `boxNodeOtherPssKb` | {'int': 3067} |
| `cookiePersistPssKb` | {'int': 3067} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3067} |
| `execDaemonWindowProcesses` | {'int': 3067} |
| `execDaemonWindowPssKb` | {'int': 3067} |
| `kind` | {'str': 3067} |
| `playwrightServerPssKb` | {'int': 3067} |
| `playwrightWorkerPssKb` | {'int': 3067} |
| `sandHostPssKb` | {'int': 3067} |
| `sessionSyncPssKb` | {'int': 3067} |
| `supervisorPssKb` | {'int': 3067} |
| `uaGovernorPssKb` | {'int': 3067} |
| `unrecognizedNodeProcesses` | {'int': 3067} |
| `unrecognizedNodePssKb` | {'int': 3067} |
| `webBotAuthPssKb` | {'int': 3067} |
| `windowRouterPssKb` | {'int': 3067} |
| `xfcePanelPssKb` | {'int': 3067} |
| `xvfbPssKb` | {'int': 3067} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 741} |
| `kind` | {'str': 741} |
| `source` | {'str': 741} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3067 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
