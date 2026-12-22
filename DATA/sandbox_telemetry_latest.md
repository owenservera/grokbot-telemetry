# sandbox_telemetry_parse — 2026-12-22 11:26:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7513274 lines=16297
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7331 |
| `process_role_sample` | 7331 |
| `store_fuse_start` | 1623 |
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
| `chromeBrowserPssKb` | {'int': 7331} |
| `chromeGpuPssKb` | {'int': 7331} |
| `chromeOtherPssKb` | {'int': 7331} |
| `chromeProcesses` | {'int': 7331} |
| `chromeProfiles` | {'int': 7331} |
| `chromeRendererMaxPssKb` | {'int': 7331} |
| `chromeRendererPssKb` | {'int': 7331} |
| `chromeRenderers` | {'int': 7331} |
| `chromeTabs` | {'int': 7331} |
| `chromeTabsProbedProfiles` | {'int': 7331} |
| `chromeUtilityPssKb` | {'int': 7331} |
| `desktopPssKb` | {'int': 7331} |
| `hostPssKb` | {'int': 7331} |
| `kind` | {'str': 7331} |
| `memAvailableKb` | {'int': 7331} |
| `memTotalKb` | {'int': 7331} |
| `otherPssKb` | {'int': 7331} |
| `processes` | {'int': 7331} |
| `pssFallbackProcesses` | {'int': 7331} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7331} |
| `boundedLogPssKb` | {'int': 7331} |
| `boxNodeOtherPssKb` | {'int': 7331} |
| `cookiePersistPssKb` | {'int': 7331} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7331} |
| `execDaemonWindowProcesses` | {'int': 7331} |
| `execDaemonWindowPssKb` | {'int': 7331} |
| `kind` | {'str': 7331} |
| `playwrightServerPssKb` | {'int': 7331} |
| `playwrightWorkerPssKb` | {'int': 7331} |
| `sandHostPssKb` | {'int': 7331} |
| `sessionSyncPssKb` | {'int': 7331} |
| `supervisorPssKb` | {'int': 7331} |
| `uaGovernorPssKb` | {'int': 7331} |
| `unrecognizedNodeProcesses` | {'int': 7331} |
| `unrecognizedNodePssKb` | {'int': 7331} |
| `webBotAuthPssKb` | {'int': 7331} |
| `windowRouterPssKb` | {'int': 7331} |
| `xfcePanelPssKb` | {'int': 7331} |
| `xvfbPssKb` | {'int': 7331} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1623} |
| `kind` | {'str': 1623} |
| `source` | {'str': 1623} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7331 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
