# sandbox_telemetry_parse — 2026-12-19 05:47:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6520508 lines=14148
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6361 |
| `process_role_sample` | 6361 |
| `store_fuse_start` | 1416 |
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
| `chromeBrowserPssKb` | {'int': 6361} |
| `chromeGpuPssKb` | {'int': 6361} |
| `chromeOtherPssKb` | {'int': 6361} |
| `chromeProcesses` | {'int': 6361} |
| `chromeProfiles` | {'int': 6361} |
| `chromeRendererMaxPssKb` | {'int': 6361} |
| `chromeRendererPssKb` | {'int': 6361} |
| `chromeRenderers` | {'int': 6361} |
| `chromeTabs` | {'int': 6361} |
| `chromeTabsProbedProfiles` | {'int': 6361} |
| `chromeUtilityPssKb` | {'int': 6361} |
| `desktopPssKb` | {'int': 6361} |
| `hostPssKb` | {'int': 6361} |
| `kind` | {'str': 6361} |
| `memAvailableKb` | {'int': 6361} |
| `memTotalKb` | {'int': 6361} |
| `otherPssKb` | {'int': 6361} |
| `processes` | {'int': 6361} |
| `pssFallbackProcesses` | {'int': 6361} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6361} |
| `boundedLogPssKb` | {'int': 6361} |
| `boxNodeOtherPssKb` | {'int': 6361} |
| `cookiePersistPssKb` | {'int': 6361} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6361} |
| `execDaemonWindowProcesses` | {'int': 6361} |
| `execDaemonWindowPssKb` | {'int': 6361} |
| `kind` | {'str': 6361} |
| `playwrightServerPssKb` | {'int': 6361} |
| `playwrightWorkerPssKb` | {'int': 6361} |
| `sandHostPssKb` | {'int': 6361} |
| `sessionSyncPssKb` | {'int': 6361} |
| `supervisorPssKb` | {'int': 6361} |
| `uaGovernorPssKb` | {'int': 6361} |
| `unrecognizedNodeProcesses` | {'int': 6361} |
| `unrecognizedNodePssKb` | {'int': 6361} |
| `webBotAuthPssKb` | {'int': 6361} |
| `windowRouterPssKb` | {'int': 6361} |
| `xfcePanelPssKb` | {'int': 6361} |
| `xvfbPssKb` | {'int': 6361} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1416} |
| `kind` | {'str': 1416} |
| `source` | {'str': 1416} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6361 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
