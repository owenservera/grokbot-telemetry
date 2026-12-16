# sandbox_telemetry_parse — 2026-12-16 09:24:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3495863 lines=7643
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3408 |
| `process_role_sample` | 3408 |
| `store_fuse_start` | 817 |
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
| `chromeBrowserPssKb` | {'int': 3408} |
| `chromeGpuPssKb` | {'int': 3408} |
| `chromeOtherPssKb` | {'int': 3408} |
| `chromeProcesses` | {'int': 3408} |
| `chromeProfiles` | {'int': 3408} |
| `chromeRendererMaxPssKb` | {'int': 3408} |
| `chromeRendererPssKb` | {'int': 3408} |
| `chromeRenderers` | {'int': 3408} |
| `chromeTabs` | {'int': 3408} |
| `chromeTabsProbedProfiles` | {'int': 3408} |
| `chromeUtilityPssKb` | {'int': 3408} |
| `desktopPssKb` | {'int': 3408} |
| `hostPssKb` | {'int': 3408} |
| `kind` | {'str': 3408} |
| `memAvailableKb` | {'int': 3408} |
| `memTotalKb` | {'int': 3408} |
| `otherPssKb` | {'int': 3408} |
| `processes` | {'int': 3408} |
| `pssFallbackProcesses` | {'int': 3408} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3408} |
| `boundedLogPssKb` | {'int': 3408} |
| `boxNodeOtherPssKb` | {'int': 3408} |
| `cookiePersistPssKb` | {'int': 3408} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3408} |
| `execDaemonWindowProcesses` | {'int': 3408} |
| `execDaemonWindowPssKb` | {'int': 3408} |
| `kind` | {'str': 3408} |
| `playwrightServerPssKb` | {'int': 3408} |
| `playwrightWorkerPssKb` | {'int': 3408} |
| `sandHostPssKb` | {'int': 3408} |
| `sessionSyncPssKb` | {'int': 3408} |
| `supervisorPssKb` | {'int': 3408} |
| `uaGovernorPssKb` | {'int': 3408} |
| `unrecognizedNodeProcesses` | {'int': 3408} |
| `unrecognizedNodePssKb` | {'int': 3408} |
| `webBotAuthPssKb` | {'int': 3408} |
| `windowRouterPssKb` | {'int': 3408} |
| `xfcePanelPssKb` | {'int': 3408} |
| `xvfbPssKb` | {'int': 3408} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 817} |
| `kind` | {'str': 817} |
| `source` | {'str': 817} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3408 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
