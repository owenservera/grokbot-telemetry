# sandbox_telemetry_parse — 2026-12-22 10:56:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7490651 lines=16248
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7309 |
| `process_role_sample` | 7309 |
| `store_fuse_start` | 1618 |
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
| `chromeBrowserPssKb` | {'int': 7309} |
| `chromeGpuPssKb` | {'int': 7309} |
| `chromeOtherPssKb` | {'int': 7309} |
| `chromeProcesses` | {'int': 7309} |
| `chromeProfiles` | {'int': 7309} |
| `chromeRendererMaxPssKb` | {'int': 7309} |
| `chromeRendererPssKb` | {'int': 7309} |
| `chromeRenderers` | {'int': 7309} |
| `chromeTabs` | {'int': 7309} |
| `chromeTabsProbedProfiles` | {'int': 7309} |
| `chromeUtilityPssKb` | {'int': 7309} |
| `desktopPssKb` | {'int': 7309} |
| `hostPssKb` | {'int': 7309} |
| `kind` | {'str': 7309} |
| `memAvailableKb` | {'int': 7309} |
| `memTotalKb` | {'int': 7309} |
| `otherPssKb` | {'int': 7309} |
| `processes` | {'int': 7309} |
| `pssFallbackProcesses` | {'int': 7309} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7309} |
| `boundedLogPssKb` | {'int': 7309} |
| `boxNodeOtherPssKb` | {'int': 7309} |
| `cookiePersistPssKb` | {'int': 7309} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7309} |
| `execDaemonWindowProcesses` | {'int': 7309} |
| `execDaemonWindowPssKb` | {'int': 7309} |
| `kind` | {'str': 7309} |
| `playwrightServerPssKb` | {'int': 7309} |
| `playwrightWorkerPssKb` | {'int': 7309} |
| `sandHostPssKb` | {'int': 7309} |
| `sessionSyncPssKb` | {'int': 7309} |
| `supervisorPssKb` | {'int': 7309} |
| `uaGovernorPssKb` | {'int': 7309} |
| `unrecognizedNodeProcesses` | {'int': 7309} |
| `unrecognizedNodePssKb` | {'int': 7309} |
| `webBotAuthPssKb` | {'int': 7309} |
| `windowRouterPssKb` | {'int': 7309} |
| `xfcePanelPssKb` | {'int': 7309} |
| `xvfbPssKb` | {'int': 7309} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1618} |
| `kind` | {'str': 1618} |
| `source` | {'str': 1618} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7309 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
