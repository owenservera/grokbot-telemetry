# sandbox_telemetry_parse — 2026-12-16 01:03:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3139065 lines=6871
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3061 |
| `process_role_sample` | 3061 |
| `store_fuse_start` | 739 |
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
| `chromeBrowserPssKb` | {'int': 3061} |
| `chromeGpuPssKb` | {'int': 3061} |
| `chromeOtherPssKb` | {'int': 3061} |
| `chromeProcesses` | {'int': 3061} |
| `chromeProfiles` | {'int': 3061} |
| `chromeRendererMaxPssKb` | {'int': 3061} |
| `chromeRendererPssKb` | {'int': 3061} |
| `chromeRenderers` | {'int': 3061} |
| `chromeTabs` | {'int': 3061} |
| `chromeTabsProbedProfiles` | {'int': 3061} |
| `chromeUtilityPssKb` | {'int': 3061} |
| `desktopPssKb` | {'int': 3061} |
| `hostPssKb` | {'int': 3061} |
| `kind` | {'str': 3061} |
| `memAvailableKb` | {'int': 3061} |
| `memTotalKb` | {'int': 3061} |
| `otherPssKb` | {'int': 3061} |
| `processes` | {'int': 3061} |
| `pssFallbackProcesses` | {'int': 3061} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3061} |
| `boundedLogPssKb` | {'int': 3061} |
| `boxNodeOtherPssKb` | {'int': 3061} |
| `cookiePersistPssKb` | {'int': 3061} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3061} |
| `execDaemonWindowProcesses` | {'int': 3061} |
| `execDaemonWindowPssKb` | {'int': 3061} |
| `kind` | {'str': 3061} |
| `playwrightServerPssKb` | {'int': 3061} |
| `playwrightWorkerPssKb` | {'int': 3061} |
| `sandHostPssKb` | {'int': 3061} |
| `sessionSyncPssKb` | {'int': 3061} |
| `supervisorPssKb` | {'int': 3061} |
| `uaGovernorPssKb` | {'int': 3061} |
| `unrecognizedNodeProcesses` | {'int': 3061} |
| `unrecognizedNodePssKb` | {'int': 3061} |
| `webBotAuthPssKb` | {'int': 3061} |
| `windowRouterPssKb` | {'int': 3061} |
| `xfcePanelPssKb` | {'int': 3061} |
| `xvfbPssKb` | {'int': 3061} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 739} |
| `kind` | {'str': 739} |
| `source` | {'str': 739} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3061 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
