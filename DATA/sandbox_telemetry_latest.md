# sandbox_telemetry_parse — 2026-12-17 18:22:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5007236 lines=10869
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4882 |
| `process_role_sample` | 4882 |
| `store_fuse_start` | 1095 |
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
| `chromeBrowserPssKb` | {'int': 4882} |
| `chromeGpuPssKb` | {'int': 4882} |
| `chromeOtherPssKb` | {'int': 4882} |
| `chromeProcesses` | {'int': 4882} |
| `chromeProfiles` | {'int': 4882} |
| `chromeRendererMaxPssKb` | {'int': 4882} |
| `chromeRendererPssKb` | {'int': 4882} |
| `chromeRenderers` | {'int': 4882} |
| `chromeTabs` | {'int': 4882} |
| `chromeTabsProbedProfiles` | {'int': 4882} |
| `chromeUtilityPssKb` | {'int': 4882} |
| `desktopPssKb` | {'int': 4882} |
| `hostPssKb` | {'int': 4882} |
| `kind` | {'str': 4882} |
| `memAvailableKb` | {'int': 4882} |
| `memTotalKb` | {'int': 4882} |
| `otherPssKb` | {'int': 4882} |
| `processes` | {'int': 4882} |
| `pssFallbackProcesses` | {'int': 4882} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4882} |
| `boundedLogPssKb` | {'int': 4882} |
| `boxNodeOtherPssKb` | {'int': 4882} |
| `cookiePersistPssKb` | {'int': 4882} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4882} |
| `execDaemonWindowProcesses` | {'int': 4882} |
| `execDaemonWindowPssKb` | {'int': 4882} |
| `kind` | {'str': 4882} |
| `playwrightServerPssKb` | {'int': 4882} |
| `playwrightWorkerPssKb` | {'int': 4882} |
| `sandHostPssKb` | {'int': 4882} |
| `sessionSyncPssKb` | {'int': 4882} |
| `supervisorPssKb` | {'int': 4882} |
| `uaGovernorPssKb` | {'int': 4882} |
| `unrecognizedNodeProcesses` | {'int': 4882} |
| `unrecognizedNodePssKb` | {'int': 4882} |
| `webBotAuthPssKb` | {'int': 4882} |
| `windowRouterPssKb` | {'int': 4882} |
| `xfcePanelPssKb` | {'int': 4882} |
| `xvfbPssKb` | {'int': 4882} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1095} |
| `kind` | {'str': 1095} |
| `source` | {'str': 1095} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4882 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
