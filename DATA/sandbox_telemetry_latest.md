# sandbox_telemetry_parse — 2026-12-22 15:28:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7674865 lines=16649
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7488 |
| `process_role_sample` | 7488 |
| `store_fuse_start` | 1661 |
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
| `chromeBrowserPssKb` | {'int': 7488} |
| `chromeGpuPssKb` | {'int': 7488} |
| `chromeOtherPssKb` | {'int': 7488} |
| `chromeProcesses` | {'int': 7488} |
| `chromeProfiles` | {'int': 7488} |
| `chromeRendererMaxPssKb` | {'int': 7488} |
| `chromeRendererPssKb` | {'int': 7488} |
| `chromeRenderers` | {'int': 7488} |
| `chromeTabs` | {'int': 7488} |
| `chromeTabsProbedProfiles` | {'int': 7488} |
| `chromeUtilityPssKb` | {'int': 7488} |
| `desktopPssKb` | {'int': 7488} |
| `hostPssKb` | {'int': 7488} |
| `kind` | {'str': 7488} |
| `memAvailableKb` | {'int': 7488} |
| `memTotalKb` | {'int': 7488} |
| `otherPssKb` | {'int': 7488} |
| `processes` | {'int': 7488} |
| `pssFallbackProcesses` | {'int': 7488} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7488} |
| `boundedLogPssKb` | {'int': 7488} |
| `boxNodeOtherPssKb` | {'int': 7488} |
| `cookiePersistPssKb` | {'int': 7488} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7488} |
| `execDaemonWindowProcesses` | {'int': 7488} |
| `execDaemonWindowPssKb` | {'int': 7488} |
| `kind` | {'str': 7488} |
| `playwrightServerPssKb` | {'int': 7488} |
| `playwrightWorkerPssKb` | {'int': 7488} |
| `sandHostPssKb` | {'int': 7488} |
| `sessionSyncPssKb` | {'int': 7488} |
| `supervisorPssKb` | {'int': 7488} |
| `uaGovernorPssKb` | {'int': 7488} |
| `unrecognizedNodeProcesses` | {'int': 7488} |
| `unrecognizedNodePssKb` | {'int': 7488} |
| `webBotAuthPssKb` | {'int': 7488} |
| `windowRouterPssKb` | {'int': 7488} |
| `xfcePanelPssKb` | {'int': 7488} |
| `xvfbPssKb` | {'int': 7488} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1661} |
| `kind` | {'str': 1661} |
| `source` | {'str': 1661} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7488 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
