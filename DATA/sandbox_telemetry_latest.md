# sandbox_telemetry_parse — 2026-12-17 17:25:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4963173 lines=10775
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4839 |
| `process_role_sample` | 4839 |
| `store_fuse_start` | 1087 |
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
| `chromeBrowserPssKb` | {'int': 4839} |
| `chromeGpuPssKb` | {'int': 4839} |
| `chromeOtherPssKb` | {'int': 4839} |
| `chromeProcesses` | {'int': 4839} |
| `chromeProfiles` | {'int': 4839} |
| `chromeRendererMaxPssKb` | {'int': 4839} |
| `chromeRendererPssKb` | {'int': 4839} |
| `chromeRenderers` | {'int': 4839} |
| `chromeTabs` | {'int': 4839} |
| `chromeTabsProbedProfiles` | {'int': 4839} |
| `chromeUtilityPssKb` | {'int': 4839} |
| `desktopPssKb` | {'int': 4839} |
| `hostPssKb` | {'int': 4839} |
| `kind` | {'str': 4839} |
| `memAvailableKb` | {'int': 4839} |
| `memTotalKb` | {'int': 4839} |
| `otherPssKb` | {'int': 4839} |
| `processes` | {'int': 4839} |
| `pssFallbackProcesses` | {'int': 4839} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4839} |
| `boundedLogPssKb` | {'int': 4839} |
| `boxNodeOtherPssKb` | {'int': 4839} |
| `cookiePersistPssKb` | {'int': 4839} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4839} |
| `execDaemonWindowProcesses` | {'int': 4839} |
| `execDaemonWindowPssKb` | {'int': 4839} |
| `kind` | {'str': 4839} |
| `playwrightServerPssKb` | {'int': 4839} |
| `playwrightWorkerPssKb` | {'int': 4839} |
| `sandHostPssKb` | {'int': 4839} |
| `sessionSyncPssKb` | {'int': 4839} |
| `supervisorPssKb` | {'int': 4839} |
| `uaGovernorPssKb` | {'int': 4839} |
| `unrecognizedNodeProcesses` | {'int': 4839} |
| `unrecognizedNodePssKb` | {'int': 4839} |
| `webBotAuthPssKb` | {'int': 4839} |
| `windowRouterPssKb` | {'int': 4839} |
| `xfcePanelPssKb` | {'int': 4839} |
| `xvfbPssKb` | {'int': 4839} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1087} |
| `kind` | {'str': 1087} |
| `source` | {'str': 1087} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4839 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
