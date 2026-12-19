# sandbox_telemetry_parse — 2026-12-19 04:58:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6482771 lines=14067
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6324 |
| `process_role_sample` | 6324 |
| `store_fuse_start` | 1409 |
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
| `chromeBrowserPssKb` | {'int': 6324} |
| `chromeGpuPssKb` | {'int': 6324} |
| `chromeOtherPssKb` | {'int': 6324} |
| `chromeProcesses` | {'int': 6324} |
| `chromeProfiles` | {'int': 6324} |
| `chromeRendererMaxPssKb` | {'int': 6324} |
| `chromeRendererPssKb` | {'int': 6324} |
| `chromeRenderers` | {'int': 6324} |
| `chromeTabs` | {'int': 6324} |
| `chromeTabsProbedProfiles` | {'int': 6324} |
| `chromeUtilityPssKb` | {'int': 6324} |
| `desktopPssKb` | {'int': 6324} |
| `hostPssKb` | {'int': 6324} |
| `kind` | {'str': 6324} |
| `memAvailableKb` | {'int': 6324} |
| `memTotalKb` | {'int': 6324} |
| `otherPssKb` | {'int': 6324} |
| `processes` | {'int': 6324} |
| `pssFallbackProcesses` | {'int': 6324} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6324} |
| `boundedLogPssKb` | {'int': 6324} |
| `boxNodeOtherPssKb` | {'int': 6324} |
| `cookiePersistPssKb` | {'int': 6324} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6324} |
| `execDaemonWindowProcesses` | {'int': 6324} |
| `execDaemonWindowPssKb` | {'int': 6324} |
| `kind` | {'str': 6324} |
| `playwrightServerPssKb` | {'int': 6324} |
| `playwrightWorkerPssKb` | {'int': 6324} |
| `sandHostPssKb` | {'int': 6324} |
| `sessionSyncPssKb` | {'int': 6324} |
| `supervisorPssKb` | {'int': 6324} |
| `uaGovernorPssKb` | {'int': 6324} |
| `unrecognizedNodeProcesses` | {'int': 6324} |
| `unrecognizedNodePssKb` | {'int': 6324} |
| `webBotAuthPssKb` | {'int': 6324} |
| `windowRouterPssKb` | {'int': 6324} |
| `xfcePanelPssKb` | {'int': 6324} |
| `xvfbPssKb` | {'int': 6324} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1409} |
| `kind` | {'str': 1409} |
| `source` | {'str': 1409} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6324 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
