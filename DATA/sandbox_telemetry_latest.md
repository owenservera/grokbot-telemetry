# sandbox_telemetry_parse — 2026-12-15 01:53:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2135794 lines=4694
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2085 |
| `process_role_sample` | 2085 |
| `store_fuse_start` | 516 |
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
| `chromeBrowserPssKb` | {'int': 2085} |
| `chromeGpuPssKb` | {'int': 2085} |
| `chromeOtherPssKb` | {'int': 2085} |
| `chromeProcesses` | {'int': 2085} |
| `chromeProfiles` | {'int': 2085} |
| `chromeRendererMaxPssKb` | {'int': 2085} |
| `chromeRendererPssKb` | {'int': 2085} |
| `chromeRenderers` | {'int': 2085} |
| `chromeTabs` | {'int': 2085} |
| `chromeTabsProbedProfiles` | {'int': 2085} |
| `chromeUtilityPssKb` | {'int': 2085} |
| `desktopPssKb` | {'int': 2085} |
| `hostPssKb` | {'int': 2085} |
| `kind` | {'str': 2085} |
| `memAvailableKb` | {'int': 2085} |
| `memTotalKb` | {'int': 2085} |
| `otherPssKb` | {'int': 2085} |
| `processes` | {'int': 2085} |
| `pssFallbackProcesses` | {'int': 2085} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2085} |
| `boundedLogPssKb` | {'int': 2085} |
| `boxNodeOtherPssKb` | {'int': 2085} |
| `cookiePersistPssKb` | {'int': 2085} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2085} |
| `execDaemonWindowProcesses` | {'int': 2085} |
| `execDaemonWindowPssKb` | {'int': 2085} |
| `kind` | {'str': 2085} |
| `playwrightServerPssKb` | {'int': 2085} |
| `playwrightWorkerPssKb` | {'int': 2085} |
| `sandHostPssKb` | {'int': 2085} |
| `sessionSyncPssKb` | {'int': 2085} |
| `supervisorPssKb` | {'int': 2085} |
| `uaGovernorPssKb` | {'int': 2085} |
| `unrecognizedNodeProcesses` | {'int': 2085} |
| `unrecognizedNodePssKb` | {'int': 2085} |
| `webBotAuthPssKb` | {'int': 2085} |
| `windowRouterPssKb` | {'int': 2085} |
| `xfcePanelPssKb` | {'int': 2085} |
| `xvfbPssKb` | {'int': 2085} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 516} |
| `kind` | {'str': 516} |
| `source` | {'str': 516} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2085 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
