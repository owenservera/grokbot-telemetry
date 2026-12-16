# sandbox_telemetry_parse — 2026-12-16 13:23:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3657113 lines=7990
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3565 |
| `process_role_sample` | 3565 |
| `store_fuse_start` | 850 |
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
| `chromeBrowserPssKb` | {'int': 3565} |
| `chromeGpuPssKb` | {'int': 3565} |
| `chromeOtherPssKb` | {'int': 3565} |
| `chromeProcesses` | {'int': 3565} |
| `chromeProfiles` | {'int': 3565} |
| `chromeRendererMaxPssKb` | {'int': 3565} |
| `chromeRendererPssKb` | {'int': 3565} |
| `chromeRenderers` | {'int': 3565} |
| `chromeTabs` | {'int': 3565} |
| `chromeTabsProbedProfiles` | {'int': 3565} |
| `chromeUtilityPssKb` | {'int': 3565} |
| `desktopPssKb` | {'int': 3565} |
| `hostPssKb` | {'int': 3565} |
| `kind` | {'str': 3565} |
| `memAvailableKb` | {'int': 3565} |
| `memTotalKb` | {'int': 3565} |
| `otherPssKb` | {'int': 3565} |
| `processes` | {'int': 3565} |
| `pssFallbackProcesses` | {'int': 3565} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3565} |
| `boundedLogPssKb` | {'int': 3565} |
| `boxNodeOtherPssKb` | {'int': 3565} |
| `cookiePersistPssKb` | {'int': 3565} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3565} |
| `execDaemonWindowProcesses` | {'int': 3565} |
| `execDaemonWindowPssKb` | {'int': 3565} |
| `kind` | {'str': 3565} |
| `playwrightServerPssKb` | {'int': 3565} |
| `playwrightWorkerPssKb` | {'int': 3565} |
| `sandHostPssKb` | {'int': 3565} |
| `sessionSyncPssKb` | {'int': 3565} |
| `supervisorPssKb` | {'int': 3565} |
| `uaGovernorPssKb` | {'int': 3565} |
| `unrecognizedNodeProcesses` | {'int': 3565} |
| `unrecognizedNodePssKb` | {'int': 3565} |
| `webBotAuthPssKb` | {'int': 3565} |
| `windowRouterPssKb` | {'int': 3565} |
| `xfcePanelPssKb` | {'int': 3565} |
| `xvfbPssKb` | {'int': 3565} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 850} |
| `kind` | {'str': 850} |
| `source` | {'str': 850} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3565 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
