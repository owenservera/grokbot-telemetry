# sandbox_telemetry_parse — 2026-12-18 06:29:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5537886 lines=12014
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5400 |
| `process_role_sample` | 5400 |
| `store_fuse_start` | 1204 |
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
| `chromeBrowserPssKb` | {'int': 5400} |
| `chromeGpuPssKb` | {'int': 5400} |
| `chromeOtherPssKb` | {'int': 5400} |
| `chromeProcesses` | {'int': 5400} |
| `chromeProfiles` | {'int': 5400} |
| `chromeRendererMaxPssKb` | {'int': 5400} |
| `chromeRendererPssKb` | {'int': 5400} |
| `chromeRenderers` | {'int': 5400} |
| `chromeTabs` | {'int': 5400} |
| `chromeTabsProbedProfiles` | {'int': 5400} |
| `chromeUtilityPssKb` | {'int': 5400} |
| `desktopPssKb` | {'int': 5400} |
| `hostPssKb` | {'int': 5400} |
| `kind` | {'str': 5400} |
| `memAvailableKb` | {'int': 5400} |
| `memTotalKb` | {'int': 5400} |
| `otherPssKb` | {'int': 5400} |
| `processes` | {'int': 5400} |
| `pssFallbackProcesses` | {'int': 5400} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5400} |
| `boundedLogPssKb` | {'int': 5400} |
| `boxNodeOtherPssKb` | {'int': 5400} |
| `cookiePersistPssKb` | {'int': 5400} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5400} |
| `execDaemonWindowProcesses` | {'int': 5400} |
| `execDaemonWindowPssKb` | {'int': 5400} |
| `kind` | {'str': 5400} |
| `playwrightServerPssKb` | {'int': 5400} |
| `playwrightWorkerPssKb` | {'int': 5400} |
| `sandHostPssKb` | {'int': 5400} |
| `sessionSyncPssKb` | {'int': 5400} |
| `supervisorPssKb` | {'int': 5400} |
| `uaGovernorPssKb` | {'int': 5400} |
| `unrecognizedNodeProcesses` | {'int': 5400} |
| `unrecognizedNodePssKb` | {'int': 5400} |
| `webBotAuthPssKb` | {'int': 5400} |
| `windowRouterPssKb` | {'int': 5400} |
| `xfcePanelPssKb` | {'int': 5400} |
| `xvfbPssKb` | {'int': 5400} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1204} |
| `kind` | {'str': 1204} |
| `source` | {'str': 1204} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5400 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
