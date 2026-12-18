# sandbox_telemetry_parse — 2026-12-18 03:00:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5380745 lines=11676
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5246 |
| `process_role_sample` | 5246 |
| `store_fuse_start` | 1174 |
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
| `chromeBrowserPssKb` | {'int': 5246} |
| `chromeGpuPssKb` | {'int': 5246} |
| `chromeOtherPssKb` | {'int': 5246} |
| `chromeProcesses` | {'int': 5246} |
| `chromeProfiles` | {'int': 5246} |
| `chromeRendererMaxPssKb` | {'int': 5246} |
| `chromeRendererPssKb` | {'int': 5246} |
| `chromeRenderers` | {'int': 5246} |
| `chromeTabs` | {'int': 5246} |
| `chromeTabsProbedProfiles` | {'int': 5246} |
| `chromeUtilityPssKb` | {'int': 5246} |
| `desktopPssKb` | {'int': 5246} |
| `hostPssKb` | {'int': 5246} |
| `kind` | {'str': 5246} |
| `memAvailableKb` | {'int': 5246} |
| `memTotalKb` | {'int': 5246} |
| `otherPssKb` | {'int': 5246} |
| `processes` | {'int': 5246} |
| `pssFallbackProcesses` | {'int': 5246} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5246} |
| `boundedLogPssKb` | {'int': 5246} |
| `boxNodeOtherPssKb` | {'int': 5246} |
| `cookiePersistPssKb` | {'int': 5246} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5246} |
| `execDaemonWindowProcesses` | {'int': 5246} |
| `execDaemonWindowPssKb` | {'int': 5246} |
| `kind` | {'str': 5246} |
| `playwrightServerPssKb` | {'int': 5246} |
| `playwrightWorkerPssKb` | {'int': 5246} |
| `sandHostPssKb` | {'int': 5246} |
| `sessionSyncPssKb` | {'int': 5246} |
| `supervisorPssKb` | {'int': 5246} |
| `uaGovernorPssKb` | {'int': 5246} |
| `unrecognizedNodeProcesses` | {'int': 5246} |
| `unrecognizedNodePssKb` | {'int': 5246} |
| `webBotAuthPssKb` | {'int': 5246} |
| `windowRouterPssKb` | {'int': 5246} |
| `xfcePanelPssKb` | {'int': 5246} |
| `xvfbPssKb` | {'int': 5246} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1174} |
| `kind` | {'str': 1174} |
| `source` | {'str': 1174} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5246 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
