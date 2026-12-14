# sandbox_telemetry_parse — 2026-12-14 15:43:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1700574 lines=3755
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1661 |
| `process_role_sample` | 1661 |
| `store_fuse_start` | 425 |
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
| `chromeBrowserPssKb` | {'int': 1661} |
| `chromeGpuPssKb` | {'int': 1661} |
| `chromeOtherPssKb` | {'int': 1661} |
| `chromeProcesses` | {'int': 1661} |
| `chromeProfiles` | {'int': 1661} |
| `chromeRendererMaxPssKb` | {'int': 1661} |
| `chromeRendererPssKb` | {'int': 1661} |
| `chromeRenderers` | {'int': 1661} |
| `chromeTabs` | {'int': 1661} |
| `chromeTabsProbedProfiles` | {'int': 1661} |
| `chromeUtilityPssKb` | {'int': 1661} |
| `desktopPssKb` | {'int': 1661} |
| `hostPssKb` | {'int': 1661} |
| `kind` | {'str': 1661} |
| `memAvailableKb` | {'int': 1661} |
| `memTotalKb` | {'int': 1661} |
| `otherPssKb` | {'int': 1661} |
| `processes` | {'int': 1661} |
| `pssFallbackProcesses` | {'int': 1661} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1661} |
| `boundedLogPssKb` | {'int': 1661} |
| `boxNodeOtherPssKb` | {'int': 1661} |
| `cookiePersistPssKb` | {'int': 1661} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1661} |
| `execDaemonWindowProcesses` | {'int': 1661} |
| `execDaemonWindowPssKb` | {'int': 1661} |
| `kind` | {'str': 1661} |
| `playwrightServerPssKb` | {'int': 1661} |
| `playwrightWorkerPssKb` | {'int': 1661} |
| `sandHostPssKb` | {'int': 1661} |
| `sessionSyncPssKb` | {'int': 1661} |
| `supervisorPssKb` | {'int': 1661} |
| `uaGovernorPssKb` | {'int': 1661} |
| `unrecognizedNodeProcesses` | {'int': 1661} |
| `unrecognizedNodePssKb` | {'int': 1661} |
| `webBotAuthPssKb` | {'int': 1661} |
| `windowRouterPssKb` | {'int': 1661} |
| `xfcePanelPssKb` | {'int': 1661} |
| `xvfbPssKb` | {'int': 1661} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 425} |
| `kind` | {'str': 425} |
| `source` | {'str': 425} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1661 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
