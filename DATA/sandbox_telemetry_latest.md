# sandbox_telemetry_parse — 2026-12-16 16:52:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3828663 lines=8348
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3733 |
| `process_role_sample` | 3733 |
| `store_fuse_start` | 872 |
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
| `chromeBrowserPssKb` | {'int': 3733} |
| `chromeGpuPssKb` | {'int': 3733} |
| `chromeOtherPssKb` | {'int': 3733} |
| `chromeProcesses` | {'int': 3733} |
| `chromeProfiles` | {'int': 3733} |
| `chromeRendererMaxPssKb` | {'int': 3733} |
| `chromeRendererPssKb` | {'int': 3733} |
| `chromeRenderers` | {'int': 3733} |
| `chromeTabs` | {'int': 3733} |
| `chromeTabsProbedProfiles` | {'int': 3733} |
| `chromeUtilityPssKb` | {'int': 3733} |
| `desktopPssKb` | {'int': 3733} |
| `hostPssKb` | {'int': 3733} |
| `kind` | {'str': 3733} |
| `memAvailableKb` | {'int': 3733} |
| `memTotalKb` | {'int': 3733} |
| `otherPssKb` | {'int': 3733} |
| `processes` | {'int': 3733} |
| `pssFallbackProcesses` | {'int': 3733} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3733} |
| `boundedLogPssKb` | {'int': 3733} |
| `boxNodeOtherPssKb` | {'int': 3733} |
| `cookiePersistPssKb` | {'int': 3733} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3733} |
| `execDaemonWindowProcesses` | {'int': 3733} |
| `execDaemonWindowPssKb` | {'int': 3733} |
| `kind` | {'str': 3733} |
| `playwrightServerPssKb` | {'int': 3733} |
| `playwrightWorkerPssKb` | {'int': 3733} |
| `sandHostPssKb` | {'int': 3733} |
| `sessionSyncPssKb` | {'int': 3733} |
| `supervisorPssKb` | {'int': 3733} |
| `uaGovernorPssKb` | {'int': 3733} |
| `unrecognizedNodeProcesses` | {'int': 3733} |
| `unrecognizedNodePssKb` | {'int': 3733} |
| `webBotAuthPssKb` | {'int': 3733} |
| `windowRouterPssKb` | {'int': 3733} |
| `xfcePanelPssKb` | {'int': 3733} |
| `xvfbPssKb` | {'int': 3733} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 872} |
| `kind` | {'str': 872} |
| `source` | {'str': 872} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3733 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
