# sandbox_telemetry_parse — 2026-12-22 22:15:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7946710 lines=17242
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7752 |
| `process_role_sample` | 7752 |
| `store_fuse_start` | 1726 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7752} |
| `chromeGpuPssKb` | {'int': 7752} |
| `chromeOtherPssKb` | {'int': 7752} |
| `chromeProcesses` | {'int': 7752} |
| `chromeProfiles` | {'int': 7752} |
| `chromeRendererMaxPssKb` | {'int': 7752} |
| `chromeRendererPssKb` | {'int': 7752} |
| `chromeRenderers` | {'int': 7752} |
| `chromeTabs` | {'int': 7752} |
| `chromeTabsProbedProfiles` | {'int': 7752} |
| `chromeUtilityPssKb` | {'int': 7752} |
| `desktopPssKb` | {'int': 7752} |
| `hostPssKb` | {'int': 7752} |
| `kind` | {'str': 7752} |
| `memAvailableKb` | {'int': 7752} |
| `memTotalKb` | {'int': 7752} |
| `otherPssKb` | {'int': 7752} |
| `processes` | {'int': 7752} |
| `pssFallbackProcesses` | {'int': 7752} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7752} |
| `boundedLogPssKb` | {'int': 7752} |
| `boxNodeOtherPssKb` | {'int': 7752} |
| `cookiePersistPssKb` | {'int': 7752} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7752} |
| `execDaemonWindowProcesses` | {'int': 7752} |
| `execDaemonWindowPssKb` | {'int': 7752} |
| `kind` | {'str': 7752} |
| `playwrightServerPssKb` | {'int': 7752} |
| `playwrightWorkerPssKb` | {'int': 7752} |
| `sandHostPssKb` | {'int': 7752} |
| `sessionSyncPssKb` | {'int': 7752} |
| `supervisorPssKb` | {'int': 7752} |
| `uaGovernorPssKb` | {'int': 7752} |
| `unrecognizedNodeProcesses` | {'int': 7752} |
| `unrecognizedNodePssKb` | {'int': 7752} |
| `webBotAuthPssKb` | {'int': 7752} |
| `windowRouterPssKb` | {'int': 7752} |
| `xfcePanelPssKb` | {'int': 7752} |
| `xvfbPssKb` | {'int': 7752} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1726} |
| `kind` | {'str': 1726} |
| `source` | {'str': 1726} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7752 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
