# sandbox_telemetry_parse — 2026-12-18 17:50:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6007567 lines=13038
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5859 |
| `process_role_sample` | 5859 |
| `store_fuse_start` | 1310 |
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
| `chromeBrowserPssKb` | {'int': 5859} |
| `chromeGpuPssKb` | {'int': 5859} |
| `chromeOtherPssKb` | {'int': 5859} |
| `chromeProcesses` | {'int': 5859} |
| `chromeProfiles` | {'int': 5859} |
| `chromeRendererMaxPssKb` | {'int': 5859} |
| `chromeRendererPssKb` | {'int': 5859} |
| `chromeRenderers` | {'int': 5859} |
| `chromeTabs` | {'int': 5859} |
| `chromeTabsProbedProfiles` | {'int': 5859} |
| `chromeUtilityPssKb` | {'int': 5859} |
| `desktopPssKb` | {'int': 5859} |
| `hostPssKb` | {'int': 5859} |
| `kind` | {'str': 5859} |
| `memAvailableKb` | {'int': 5859} |
| `memTotalKb` | {'int': 5859} |
| `otherPssKb` | {'int': 5859} |
| `processes` | {'int': 5859} |
| `pssFallbackProcesses` | {'int': 5859} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5859} |
| `boundedLogPssKb` | {'int': 5859} |
| `boxNodeOtherPssKb` | {'int': 5859} |
| `cookiePersistPssKb` | {'int': 5859} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5859} |
| `execDaemonWindowProcesses` | {'int': 5859} |
| `execDaemonWindowPssKb` | {'int': 5859} |
| `kind` | {'str': 5859} |
| `playwrightServerPssKb` | {'int': 5859} |
| `playwrightWorkerPssKb` | {'int': 5859} |
| `sandHostPssKb` | {'int': 5859} |
| `sessionSyncPssKb` | {'int': 5859} |
| `supervisorPssKb` | {'int': 5859} |
| `uaGovernorPssKb` | {'int': 5859} |
| `unrecognizedNodeProcesses` | {'int': 5859} |
| `unrecognizedNodePssKb` | {'int': 5859} |
| `webBotAuthPssKb` | {'int': 5859} |
| `windowRouterPssKb` | {'int': 5859} |
| `xfcePanelPssKb` | {'int': 5859} |
| `xvfbPssKb` | {'int': 5859} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1310} |
| `kind` | {'str': 1310} |
| `source` | {'str': 1310} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5859 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
