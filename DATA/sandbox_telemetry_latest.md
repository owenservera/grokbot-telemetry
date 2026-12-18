# sandbox_telemetry_parse — 2026-12-18 03:38:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5411442 lines=11743
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5276 |
| `process_role_sample` | 5276 |
| `store_fuse_start` | 1181 |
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
| `chromeBrowserPssKb` | {'int': 5276} |
| `chromeGpuPssKb` | {'int': 5276} |
| `chromeOtherPssKb` | {'int': 5276} |
| `chromeProcesses` | {'int': 5276} |
| `chromeProfiles` | {'int': 5276} |
| `chromeRendererMaxPssKb` | {'int': 5276} |
| `chromeRendererPssKb` | {'int': 5276} |
| `chromeRenderers` | {'int': 5276} |
| `chromeTabs` | {'int': 5276} |
| `chromeTabsProbedProfiles` | {'int': 5276} |
| `chromeUtilityPssKb` | {'int': 5276} |
| `desktopPssKb` | {'int': 5276} |
| `hostPssKb` | {'int': 5276} |
| `kind` | {'str': 5276} |
| `memAvailableKb` | {'int': 5276} |
| `memTotalKb` | {'int': 5276} |
| `otherPssKb` | {'int': 5276} |
| `processes` | {'int': 5276} |
| `pssFallbackProcesses` | {'int': 5276} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5276} |
| `boundedLogPssKb` | {'int': 5276} |
| `boxNodeOtherPssKb` | {'int': 5276} |
| `cookiePersistPssKb` | {'int': 5276} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5276} |
| `execDaemonWindowProcesses` | {'int': 5276} |
| `execDaemonWindowPssKb` | {'int': 5276} |
| `kind` | {'str': 5276} |
| `playwrightServerPssKb` | {'int': 5276} |
| `playwrightWorkerPssKb` | {'int': 5276} |
| `sandHostPssKb` | {'int': 5276} |
| `sessionSyncPssKb` | {'int': 5276} |
| `supervisorPssKb` | {'int': 5276} |
| `uaGovernorPssKb` | {'int': 5276} |
| `unrecognizedNodeProcesses` | {'int': 5276} |
| `unrecognizedNodePssKb` | {'int': 5276} |
| `webBotAuthPssKb` | {'int': 5276} |
| `windowRouterPssKb` | {'int': 5276} |
| `xfcePanelPssKb` | {'int': 5276} |
| `xvfbPssKb` | {'int': 5276} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1181} |
| `kind` | {'str': 1181} |
| `source` | {'str': 1181} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5276 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
