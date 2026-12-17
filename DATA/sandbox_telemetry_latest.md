# sandbox_telemetry_parse — 2026-12-17 20:24:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5094816 lines=11062
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4967 |
| `process_role_sample` | 4967 |
| `store_fuse_start` | 1118 |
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
| `chromeBrowserPssKb` | {'int': 4967} |
| `chromeGpuPssKb` | {'int': 4967} |
| `chromeOtherPssKb` | {'int': 4967} |
| `chromeProcesses` | {'int': 4967} |
| `chromeProfiles` | {'int': 4967} |
| `chromeRendererMaxPssKb` | {'int': 4967} |
| `chromeRendererPssKb` | {'int': 4967} |
| `chromeRenderers` | {'int': 4967} |
| `chromeTabs` | {'int': 4967} |
| `chromeTabsProbedProfiles` | {'int': 4967} |
| `chromeUtilityPssKb` | {'int': 4967} |
| `desktopPssKb` | {'int': 4967} |
| `hostPssKb` | {'int': 4967} |
| `kind` | {'str': 4967} |
| `memAvailableKb` | {'int': 4967} |
| `memTotalKb` | {'int': 4967} |
| `otherPssKb` | {'int': 4967} |
| `processes` | {'int': 4967} |
| `pssFallbackProcesses` | {'int': 4967} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4967} |
| `boundedLogPssKb` | {'int': 4967} |
| `boxNodeOtherPssKb` | {'int': 4967} |
| `cookiePersistPssKb` | {'int': 4967} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4967} |
| `execDaemonWindowProcesses` | {'int': 4967} |
| `execDaemonWindowPssKb` | {'int': 4967} |
| `kind` | {'str': 4967} |
| `playwrightServerPssKb` | {'int': 4967} |
| `playwrightWorkerPssKb` | {'int': 4967} |
| `sandHostPssKb` | {'int': 4967} |
| `sessionSyncPssKb` | {'int': 4967} |
| `supervisorPssKb` | {'int': 4967} |
| `uaGovernorPssKb` | {'int': 4967} |
| `unrecognizedNodeProcesses` | {'int': 4967} |
| `unrecognizedNodePssKb` | {'int': 4967} |
| `webBotAuthPssKb` | {'int': 4967} |
| `windowRouterPssKb` | {'int': 4967} |
| `xfcePanelPssKb` | {'int': 4967} |
| `xvfbPssKb` | {'int': 4967} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1118} |
| `kind` | {'str': 1118} |
| `source` | {'str': 1118} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4967 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
