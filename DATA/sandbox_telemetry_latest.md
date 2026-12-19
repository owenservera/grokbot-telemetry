# sandbox_telemetry_parse — 2026-12-19 02:28:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6380480 lines=13844
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6224 |
| `process_role_sample` | 6224 |
| `store_fuse_start` | 1386 |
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
| `chromeBrowserPssKb` | {'int': 6224} |
| `chromeGpuPssKb` | {'int': 6224} |
| `chromeOtherPssKb` | {'int': 6224} |
| `chromeProcesses` | {'int': 6224} |
| `chromeProfiles` | {'int': 6224} |
| `chromeRendererMaxPssKb` | {'int': 6224} |
| `chromeRendererPssKb` | {'int': 6224} |
| `chromeRenderers` | {'int': 6224} |
| `chromeTabs` | {'int': 6224} |
| `chromeTabsProbedProfiles` | {'int': 6224} |
| `chromeUtilityPssKb` | {'int': 6224} |
| `desktopPssKb` | {'int': 6224} |
| `hostPssKb` | {'int': 6224} |
| `kind` | {'str': 6224} |
| `memAvailableKb` | {'int': 6224} |
| `memTotalKb` | {'int': 6224} |
| `otherPssKb` | {'int': 6224} |
| `processes` | {'int': 6224} |
| `pssFallbackProcesses` | {'int': 6224} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6224} |
| `boundedLogPssKb` | {'int': 6224} |
| `boxNodeOtherPssKb` | {'int': 6224} |
| `cookiePersistPssKb` | {'int': 6224} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6224} |
| `execDaemonWindowProcesses` | {'int': 6224} |
| `execDaemonWindowPssKb` | {'int': 6224} |
| `kind` | {'str': 6224} |
| `playwrightServerPssKb` | {'int': 6224} |
| `playwrightWorkerPssKb` | {'int': 6224} |
| `sandHostPssKb` | {'int': 6224} |
| `sessionSyncPssKb` | {'int': 6224} |
| `supervisorPssKb` | {'int': 6224} |
| `uaGovernorPssKb` | {'int': 6224} |
| `unrecognizedNodeProcesses` | {'int': 6224} |
| `unrecognizedNodePssKb` | {'int': 6224} |
| `webBotAuthPssKb` | {'int': 6224} |
| `windowRouterPssKb` | {'int': 6224} |
| `xfcePanelPssKb` | {'int': 6224} |
| `xvfbPssKb` | {'int': 6224} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1386} |
| `kind` | {'str': 1386} |
| `source` | {'str': 1386} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6224 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
