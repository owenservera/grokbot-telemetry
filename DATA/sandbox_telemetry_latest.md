# sandbox_telemetry_parse — 2026-12-14 15:04:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1665892 lines=3683
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1627 |
| `process_role_sample` | 1627 |
| `store_fuse_start` | 421 |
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
| `chromeBrowserPssKb` | {'int': 1627} |
| `chromeGpuPssKb` | {'int': 1627} |
| `chromeOtherPssKb` | {'int': 1627} |
| `chromeProcesses` | {'int': 1627} |
| `chromeProfiles` | {'int': 1627} |
| `chromeRendererMaxPssKb` | {'int': 1627} |
| `chromeRendererPssKb` | {'int': 1627} |
| `chromeRenderers` | {'int': 1627} |
| `chromeTabs` | {'int': 1627} |
| `chromeTabsProbedProfiles` | {'int': 1627} |
| `chromeUtilityPssKb` | {'int': 1627} |
| `desktopPssKb` | {'int': 1627} |
| `hostPssKb` | {'int': 1627} |
| `kind` | {'str': 1627} |
| `memAvailableKb` | {'int': 1627} |
| `memTotalKb` | {'int': 1627} |
| `otherPssKb` | {'int': 1627} |
| `processes` | {'int': 1627} |
| `pssFallbackProcesses` | {'int': 1627} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1627} |
| `boundedLogPssKb` | {'int': 1627} |
| `boxNodeOtherPssKb` | {'int': 1627} |
| `cookiePersistPssKb` | {'int': 1627} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1627} |
| `execDaemonWindowProcesses` | {'int': 1627} |
| `execDaemonWindowPssKb` | {'int': 1627} |
| `kind` | {'str': 1627} |
| `playwrightServerPssKb` | {'int': 1627} |
| `playwrightWorkerPssKb` | {'int': 1627} |
| `sandHostPssKb` | {'int': 1627} |
| `sessionSyncPssKb` | {'int': 1627} |
| `supervisorPssKb` | {'int': 1627} |
| `uaGovernorPssKb` | {'int': 1627} |
| `unrecognizedNodeProcesses` | {'int': 1627} |
| `unrecognizedNodePssKb` | {'int': 1627} |
| `webBotAuthPssKb` | {'int': 1627} |
| `windowRouterPssKb` | {'int': 1627} |
| `xfcePanelPssKb` | {'int': 1627} |
| `xvfbPssKb` | {'int': 1627} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 421} |
| `kind` | {'str': 421} |
| `source` | {'str': 421} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1627 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
