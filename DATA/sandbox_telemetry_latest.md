# sandbox_telemetry_parse — 2026-12-22 06:23:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7314457 lines=15861
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7138 |
| `process_role_sample` | 7138 |
| `store_fuse_start` | 1573 |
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
| `chromeBrowserPssKb` | {'int': 7138} |
| `chromeGpuPssKb` | {'int': 7138} |
| `chromeOtherPssKb` | {'int': 7138} |
| `chromeProcesses` | {'int': 7138} |
| `chromeProfiles` | {'int': 7138} |
| `chromeRendererMaxPssKb` | {'int': 7138} |
| `chromeRendererPssKb` | {'int': 7138} |
| `chromeRenderers` | {'int': 7138} |
| `chromeTabs` | {'int': 7138} |
| `chromeTabsProbedProfiles` | {'int': 7138} |
| `chromeUtilityPssKb` | {'int': 7138} |
| `desktopPssKb` | {'int': 7138} |
| `hostPssKb` | {'int': 7138} |
| `kind` | {'str': 7138} |
| `memAvailableKb` | {'int': 7138} |
| `memTotalKb` | {'int': 7138} |
| `otherPssKb` | {'int': 7138} |
| `processes` | {'int': 7138} |
| `pssFallbackProcesses` | {'int': 7138} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7138} |
| `boundedLogPssKb` | {'int': 7138} |
| `boxNodeOtherPssKb` | {'int': 7138} |
| `cookiePersistPssKb` | {'int': 7138} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7138} |
| `execDaemonWindowProcesses` | {'int': 7138} |
| `execDaemonWindowPssKb` | {'int': 7138} |
| `kind` | {'str': 7138} |
| `playwrightServerPssKb` | {'int': 7138} |
| `playwrightWorkerPssKb` | {'int': 7138} |
| `sandHostPssKb` | {'int': 7138} |
| `sessionSyncPssKb` | {'int': 7138} |
| `supervisorPssKb` | {'int': 7138} |
| `uaGovernorPssKb` | {'int': 7138} |
| `unrecognizedNodeProcesses` | {'int': 7138} |
| `unrecognizedNodePssKb` | {'int': 7138} |
| `webBotAuthPssKb` | {'int': 7138} |
| `windowRouterPssKb` | {'int': 7138} |
| `xfcePanelPssKb` | {'int': 7138} |
| `xvfbPssKb` | {'int': 7138} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1573} |
| `kind` | {'str': 1573} |
| `source` | {'str': 1573} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7138 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
