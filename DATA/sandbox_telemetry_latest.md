# sandbox_telemetry_parse — 2026-12-17 22:29:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5187298 lines=11262
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5057 |
| `process_role_sample` | 5057 |
| `store_fuse_start` | 1138 |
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
| `chromeBrowserPssKb` | {'int': 5057} |
| `chromeGpuPssKb` | {'int': 5057} |
| `chromeOtherPssKb` | {'int': 5057} |
| `chromeProcesses` | {'int': 5057} |
| `chromeProfiles` | {'int': 5057} |
| `chromeRendererMaxPssKb` | {'int': 5057} |
| `chromeRendererPssKb` | {'int': 5057} |
| `chromeRenderers` | {'int': 5057} |
| `chromeTabs` | {'int': 5057} |
| `chromeTabsProbedProfiles` | {'int': 5057} |
| `chromeUtilityPssKb` | {'int': 5057} |
| `desktopPssKb` | {'int': 5057} |
| `hostPssKb` | {'int': 5057} |
| `kind` | {'str': 5057} |
| `memAvailableKb` | {'int': 5057} |
| `memTotalKb` | {'int': 5057} |
| `otherPssKb` | {'int': 5057} |
| `processes` | {'int': 5057} |
| `pssFallbackProcesses` | {'int': 5057} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5057} |
| `boundedLogPssKb` | {'int': 5057} |
| `boxNodeOtherPssKb` | {'int': 5057} |
| `cookiePersistPssKb` | {'int': 5057} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5057} |
| `execDaemonWindowProcesses` | {'int': 5057} |
| `execDaemonWindowPssKb` | {'int': 5057} |
| `kind` | {'str': 5057} |
| `playwrightServerPssKb` | {'int': 5057} |
| `playwrightWorkerPssKb` | {'int': 5057} |
| `sandHostPssKb` | {'int': 5057} |
| `sessionSyncPssKb` | {'int': 5057} |
| `supervisorPssKb` | {'int': 5057} |
| `uaGovernorPssKb` | {'int': 5057} |
| `unrecognizedNodeProcesses` | {'int': 5057} |
| `unrecognizedNodePssKb` | {'int': 5057} |
| `webBotAuthPssKb` | {'int': 5057} |
| `windowRouterPssKb` | {'int': 5057} |
| `xfcePanelPssKb` | {'int': 5057} |
| `xvfbPssKb` | {'int': 5057} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1138} |
| `kind` | {'str': 1138} |
| `source` | {'str': 1138} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5057 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
