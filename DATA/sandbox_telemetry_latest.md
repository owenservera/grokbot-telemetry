# sandbox_telemetry_parse — 2026-12-14 19:27:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1856968 lines=4096
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1813 |
| `process_role_sample` | 1813 |
| `store_fuse_start` | 462 |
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
| `chromeBrowserPssKb` | {'int': 1813} |
| `chromeGpuPssKb` | {'int': 1813} |
| `chromeOtherPssKb` | {'int': 1813} |
| `chromeProcesses` | {'int': 1813} |
| `chromeProfiles` | {'int': 1813} |
| `chromeRendererMaxPssKb` | {'int': 1813} |
| `chromeRendererPssKb` | {'int': 1813} |
| `chromeRenderers` | {'int': 1813} |
| `chromeTabs` | {'int': 1813} |
| `chromeTabsProbedProfiles` | {'int': 1813} |
| `chromeUtilityPssKb` | {'int': 1813} |
| `desktopPssKb` | {'int': 1813} |
| `hostPssKb` | {'int': 1813} |
| `kind` | {'str': 1813} |
| `memAvailableKb` | {'int': 1813} |
| `memTotalKb` | {'int': 1813} |
| `otherPssKb` | {'int': 1813} |
| `processes` | {'int': 1813} |
| `pssFallbackProcesses` | {'int': 1813} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1813} |
| `boundedLogPssKb` | {'int': 1813} |
| `boxNodeOtherPssKb` | {'int': 1813} |
| `cookiePersistPssKb` | {'int': 1813} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1813} |
| `execDaemonWindowProcesses` | {'int': 1813} |
| `execDaemonWindowPssKb` | {'int': 1813} |
| `kind` | {'str': 1813} |
| `playwrightServerPssKb` | {'int': 1813} |
| `playwrightWorkerPssKb` | {'int': 1813} |
| `sandHostPssKb` | {'int': 1813} |
| `sessionSyncPssKb` | {'int': 1813} |
| `supervisorPssKb` | {'int': 1813} |
| `uaGovernorPssKb` | {'int': 1813} |
| `unrecognizedNodeProcesses` | {'int': 1813} |
| `unrecognizedNodePssKb` | {'int': 1813} |
| `webBotAuthPssKb` | {'int': 1813} |
| `windowRouterPssKb` | {'int': 1813} |
| `xfcePanelPssKb` | {'int': 1813} |
| `xvfbPssKb` | {'int': 1813} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 462} |
| `kind` | {'str': 462} |
| `source` | {'str': 462} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1813 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
