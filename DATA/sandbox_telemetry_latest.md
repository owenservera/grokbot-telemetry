# sandbox_telemetry_parse — 2026-12-18 14:07:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5859907 lines=12712
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5715 |
| `process_role_sample` | 5715 |
| `store_fuse_start` | 1272 |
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
| `chromeBrowserPssKb` | {'int': 5715} |
| `chromeGpuPssKb` | {'int': 5715} |
| `chromeOtherPssKb` | {'int': 5715} |
| `chromeProcesses` | {'int': 5715} |
| `chromeProfiles` | {'int': 5715} |
| `chromeRendererMaxPssKb` | {'int': 5715} |
| `chromeRendererPssKb` | {'int': 5715} |
| `chromeRenderers` | {'int': 5715} |
| `chromeTabs` | {'int': 5715} |
| `chromeTabsProbedProfiles` | {'int': 5715} |
| `chromeUtilityPssKb` | {'int': 5715} |
| `desktopPssKb` | {'int': 5715} |
| `hostPssKb` | {'int': 5715} |
| `kind` | {'str': 5715} |
| `memAvailableKb` | {'int': 5715} |
| `memTotalKb` | {'int': 5715} |
| `otherPssKb` | {'int': 5715} |
| `processes` | {'int': 5715} |
| `pssFallbackProcesses` | {'int': 5715} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5715} |
| `boundedLogPssKb` | {'int': 5715} |
| `boxNodeOtherPssKb` | {'int': 5715} |
| `cookiePersistPssKb` | {'int': 5715} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5715} |
| `execDaemonWindowProcesses` | {'int': 5715} |
| `execDaemonWindowPssKb` | {'int': 5715} |
| `kind` | {'str': 5715} |
| `playwrightServerPssKb` | {'int': 5715} |
| `playwrightWorkerPssKb` | {'int': 5715} |
| `sandHostPssKb` | {'int': 5715} |
| `sessionSyncPssKb` | {'int': 5715} |
| `supervisorPssKb` | {'int': 5715} |
| `uaGovernorPssKb` | {'int': 5715} |
| `unrecognizedNodeProcesses` | {'int': 5715} |
| `unrecognizedNodePssKb` | {'int': 5715} |
| `webBotAuthPssKb` | {'int': 5715} |
| `windowRouterPssKb` | {'int': 5715} |
| `xfcePanelPssKb` | {'int': 5715} |
| `xvfbPssKb` | {'int': 5715} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1272} |
| `kind` | {'str': 1272} |
| `source` | {'str': 1272} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5715 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
