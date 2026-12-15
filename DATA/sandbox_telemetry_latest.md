# sandbox_telemetry_parse — 2026-12-15 11:28:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2542124 lines=5581
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2480 |
| `process_role_sample` | 2480 |
| `store_fuse_start` | 613 |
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
| `chromeBrowserPssKb` | {'int': 2480} |
| `chromeGpuPssKb` | {'int': 2480} |
| `chromeOtherPssKb` | {'int': 2480} |
| `chromeProcesses` | {'int': 2480} |
| `chromeProfiles` | {'int': 2480} |
| `chromeRendererMaxPssKb` | {'int': 2480} |
| `chromeRendererPssKb` | {'int': 2480} |
| `chromeRenderers` | {'int': 2480} |
| `chromeTabs` | {'int': 2480} |
| `chromeTabsProbedProfiles` | {'int': 2480} |
| `chromeUtilityPssKb` | {'int': 2480} |
| `desktopPssKb` | {'int': 2480} |
| `hostPssKb` | {'int': 2480} |
| `kind` | {'str': 2480} |
| `memAvailableKb` | {'int': 2480} |
| `memTotalKb` | {'int': 2480} |
| `otherPssKb` | {'int': 2480} |
| `processes` | {'int': 2480} |
| `pssFallbackProcesses` | {'int': 2480} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2480} |
| `boundedLogPssKb` | {'int': 2480} |
| `boxNodeOtherPssKb` | {'int': 2480} |
| `cookiePersistPssKb` | {'int': 2480} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2480} |
| `execDaemonWindowProcesses` | {'int': 2480} |
| `execDaemonWindowPssKb` | {'int': 2480} |
| `kind` | {'str': 2480} |
| `playwrightServerPssKb` | {'int': 2480} |
| `playwrightWorkerPssKb` | {'int': 2480} |
| `sandHostPssKb` | {'int': 2480} |
| `sessionSyncPssKb` | {'int': 2480} |
| `supervisorPssKb` | {'int': 2480} |
| `uaGovernorPssKb` | {'int': 2480} |
| `unrecognizedNodeProcesses` | {'int': 2480} |
| `unrecognizedNodePssKb` | {'int': 2480} |
| `webBotAuthPssKb` | {'int': 2480} |
| `windowRouterPssKb` | {'int': 2480} |
| `xfcePanelPssKb` | {'int': 2480} |
| `xvfbPssKb` | {'int': 2480} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 613} |
| `kind` | {'str': 613} |
| `source` | {'str': 613} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2480 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
