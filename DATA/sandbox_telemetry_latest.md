# sandbox_telemetry_parse — 2026-12-15 21:35:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2990821 lines=6548
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2917 |
| `process_role_sample` | 2917 |
| `store_fuse_start` | 704 |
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
| `chromeBrowserPssKb` | {'int': 2917} |
| `chromeGpuPssKb` | {'int': 2917} |
| `chromeOtherPssKb` | {'int': 2917} |
| `chromeProcesses` | {'int': 2917} |
| `chromeProfiles` | {'int': 2917} |
| `chromeRendererMaxPssKb` | {'int': 2917} |
| `chromeRendererPssKb` | {'int': 2917} |
| `chromeRenderers` | {'int': 2917} |
| `chromeTabs` | {'int': 2917} |
| `chromeTabsProbedProfiles` | {'int': 2917} |
| `chromeUtilityPssKb` | {'int': 2917} |
| `desktopPssKb` | {'int': 2917} |
| `hostPssKb` | {'int': 2917} |
| `kind` | {'str': 2917} |
| `memAvailableKb` | {'int': 2917} |
| `memTotalKb` | {'int': 2917} |
| `otherPssKb` | {'int': 2917} |
| `processes` | {'int': 2917} |
| `pssFallbackProcesses` | {'int': 2917} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2917} |
| `boundedLogPssKb` | {'int': 2917} |
| `boxNodeOtherPssKb` | {'int': 2917} |
| `cookiePersistPssKb` | {'int': 2917} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2917} |
| `execDaemonWindowProcesses` | {'int': 2917} |
| `execDaemonWindowPssKb` | {'int': 2917} |
| `kind` | {'str': 2917} |
| `playwrightServerPssKb` | {'int': 2917} |
| `playwrightWorkerPssKb` | {'int': 2917} |
| `sandHostPssKb` | {'int': 2917} |
| `sessionSyncPssKb` | {'int': 2917} |
| `supervisorPssKb` | {'int': 2917} |
| `uaGovernorPssKb` | {'int': 2917} |
| `unrecognizedNodeProcesses` | {'int': 2917} |
| `unrecognizedNodePssKb` | {'int': 2917} |
| `webBotAuthPssKb` | {'int': 2917} |
| `windowRouterPssKb` | {'int': 2917} |
| `xfcePanelPssKb` | {'int': 2917} |
| `xvfbPssKb` | {'int': 2917} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 704} |
| `kind` | {'str': 704} |
| `source` | {'str': 704} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2917 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
