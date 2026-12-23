# sandbox_telemetry_parse — 2026-12-23 01:52:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8096100 lines=17569
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7897 |
| `process_role_sample` | 7897 |
| `store_fuse_start` | 1763 |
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
| `chromeBrowserPssKb` | {'int': 7897} |
| `chromeGpuPssKb` | {'int': 7897} |
| `chromeOtherPssKb` | {'int': 7897} |
| `chromeProcesses` | {'int': 7897} |
| `chromeProfiles` | {'int': 7897} |
| `chromeRendererMaxPssKb` | {'int': 7897} |
| `chromeRendererPssKb` | {'int': 7897} |
| `chromeRenderers` | {'int': 7897} |
| `chromeTabs` | {'int': 7897} |
| `chromeTabsProbedProfiles` | {'int': 7897} |
| `chromeUtilityPssKb` | {'int': 7897} |
| `desktopPssKb` | {'int': 7897} |
| `hostPssKb` | {'int': 7897} |
| `kind` | {'str': 7897} |
| `memAvailableKb` | {'int': 7897} |
| `memTotalKb` | {'int': 7897} |
| `otherPssKb` | {'int': 7897} |
| `processes` | {'int': 7897} |
| `pssFallbackProcesses` | {'int': 7897} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7897} |
| `boundedLogPssKb` | {'int': 7897} |
| `boxNodeOtherPssKb` | {'int': 7897} |
| `cookiePersistPssKb` | {'int': 7897} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7897} |
| `execDaemonWindowProcesses` | {'int': 7897} |
| `execDaemonWindowPssKb` | {'int': 7897} |
| `kind` | {'str': 7897} |
| `playwrightServerPssKb` | {'int': 7897} |
| `playwrightWorkerPssKb` | {'int': 7897} |
| `sandHostPssKb` | {'int': 7897} |
| `sessionSyncPssKb` | {'int': 7897} |
| `supervisorPssKb` | {'int': 7897} |
| `uaGovernorPssKb` | {'int': 7897} |
| `unrecognizedNodeProcesses` | {'int': 7897} |
| `unrecognizedNodePssKb` | {'int': 7897} |
| `webBotAuthPssKb` | {'int': 7897} |
| `windowRouterPssKb` | {'int': 7897} |
| `xfcePanelPssKb` | {'int': 7897} |
| `xvfbPssKb` | {'int': 7897} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1763} |
| `kind` | {'str': 1763} |
| `source` | {'str': 1763} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7897 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
