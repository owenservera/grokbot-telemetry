# sandbox_telemetry_parse — 2026-12-18 14:38:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5879321 lines=12754
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5734 |
| `process_role_sample` | 5734 |
| `store_fuse_start` | 1276 |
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
| `chromeBrowserPssKb` | {'int': 5734} |
| `chromeGpuPssKb` | {'int': 5734} |
| `chromeOtherPssKb` | {'int': 5734} |
| `chromeProcesses` | {'int': 5734} |
| `chromeProfiles` | {'int': 5734} |
| `chromeRendererMaxPssKb` | {'int': 5734} |
| `chromeRendererPssKb` | {'int': 5734} |
| `chromeRenderers` | {'int': 5734} |
| `chromeTabs` | {'int': 5734} |
| `chromeTabsProbedProfiles` | {'int': 5734} |
| `chromeUtilityPssKb` | {'int': 5734} |
| `desktopPssKb` | {'int': 5734} |
| `hostPssKb` | {'int': 5734} |
| `kind` | {'str': 5734} |
| `memAvailableKb` | {'int': 5734} |
| `memTotalKb` | {'int': 5734} |
| `otherPssKb` | {'int': 5734} |
| `processes` | {'int': 5734} |
| `pssFallbackProcesses` | {'int': 5734} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5734} |
| `boundedLogPssKb` | {'int': 5734} |
| `boxNodeOtherPssKb` | {'int': 5734} |
| `cookiePersistPssKb` | {'int': 5734} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5734} |
| `execDaemonWindowProcesses` | {'int': 5734} |
| `execDaemonWindowPssKb` | {'int': 5734} |
| `kind` | {'str': 5734} |
| `playwrightServerPssKb` | {'int': 5734} |
| `playwrightWorkerPssKb` | {'int': 5734} |
| `sandHostPssKb` | {'int': 5734} |
| `sessionSyncPssKb` | {'int': 5734} |
| `supervisorPssKb` | {'int': 5734} |
| `uaGovernorPssKb` | {'int': 5734} |
| `unrecognizedNodeProcesses` | {'int': 5734} |
| `unrecognizedNodePssKb` | {'int': 5734} |
| `webBotAuthPssKb` | {'int': 5734} |
| `windowRouterPssKb` | {'int': 5734} |
| `xfcePanelPssKb` | {'int': 5734} |
| `xvfbPssKb` | {'int': 5734} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1276} |
| `kind` | {'str': 1276} |
| `source` | {'str': 1276} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5734 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
