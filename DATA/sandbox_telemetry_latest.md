# sandbox_telemetry_parse — 2026-12-14 22:03:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1963833 lines=4328
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1917 |
| `process_role_sample` | 1917 |
| `store_fuse_start` | 486 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1917} |
| `chromeGpuPssKb` | {'int': 1917} |
| `chromeOtherPssKb` | {'int': 1917} |
| `chromeProcesses` | {'int': 1917} |
| `chromeProfiles` | {'int': 1917} |
| `chromeRendererMaxPssKb` | {'int': 1917} |
| `chromeRendererPssKb` | {'int': 1917} |
| `chromeRenderers` | {'int': 1917} |
| `chromeTabs` | {'int': 1917} |
| `chromeTabsProbedProfiles` | {'int': 1917} |
| `chromeUtilityPssKb` | {'int': 1917} |
| `desktopPssKb` | {'int': 1917} |
| `hostPssKb` | {'int': 1917} |
| `kind` | {'str': 1917} |
| `memAvailableKb` | {'int': 1917} |
| `memTotalKb` | {'int': 1917} |
| `otherPssKb` | {'int': 1917} |
| `processes` | {'int': 1917} |
| `pssFallbackProcesses` | {'int': 1917} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1917} |
| `boundedLogPssKb` | {'int': 1917} |
| `boxNodeOtherPssKb` | {'int': 1917} |
| `cookiePersistPssKb` | {'int': 1917} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1917} |
| `execDaemonWindowProcesses` | {'int': 1917} |
| `execDaemonWindowPssKb` | {'int': 1917} |
| `kind` | {'str': 1917} |
| `playwrightServerPssKb` | {'int': 1917} |
| `playwrightWorkerPssKb` | {'int': 1917} |
| `sandHostPssKb` | {'int': 1917} |
| `sessionSyncPssKb` | {'int': 1917} |
| `supervisorPssKb` | {'int': 1917} |
| `uaGovernorPssKb` | {'int': 1917} |
| `unrecognizedNodeProcesses` | {'int': 1917} |
| `unrecognizedNodePssKb` | {'int': 1917} |
| `webBotAuthPssKb` | {'int': 1917} |
| `windowRouterPssKb` | {'int': 1917} |
| `xfcePanelPssKb` | {'int': 1917} |
| `xvfbPssKb` | {'int': 1917} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 486} |
| `kind` | {'str': 486} |
| `source` | {'str': 486} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1917 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
