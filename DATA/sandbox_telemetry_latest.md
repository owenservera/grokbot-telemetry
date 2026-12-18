# sandbox_telemetry_parse — 2026-12-18 23:54:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6267272 lines=13601
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6113 |
| `process_role_sample` | 6113 |
| `store_fuse_start` | 1365 |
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
| `chromeBrowserPssKb` | {'int': 6113} |
| `chromeGpuPssKb` | {'int': 6113} |
| `chromeOtherPssKb` | {'int': 6113} |
| `chromeProcesses` | {'int': 6113} |
| `chromeProfiles` | {'int': 6113} |
| `chromeRendererMaxPssKb` | {'int': 6113} |
| `chromeRendererPssKb` | {'int': 6113} |
| `chromeRenderers` | {'int': 6113} |
| `chromeTabs` | {'int': 6113} |
| `chromeTabsProbedProfiles` | {'int': 6113} |
| `chromeUtilityPssKb` | {'int': 6113} |
| `desktopPssKb` | {'int': 6113} |
| `hostPssKb` | {'int': 6113} |
| `kind` | {'str': 6113} |
| `memAvailableKb` | {'int': 6113} |
| `memTotalKb` | {'int': 6113} |
| `otherPssKb` | {'int': 6113} |
| `processes` | {'int': 6113} |
| `pssFallbackProcesses` | {'int': 6113} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6113} |
| `boundedLogPssKb` | {'int': 6113} |
| `boxNodeOtherPssKb` | {'int': 6113} |
| `cookiePersistPssKb` | {'int': 6113} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6113} |
| `execDaemonWindowProcesses` | {'int': 6113} |
| `execDaemonWindowPssKb` | {'int': 6113} |
| `kind` | {'str': 6113} |
| `playwrightServerPssKb` | {'int': 6113} |
| `playwrightWorkerPssKb` | {'int': 6113} |
| `sandHostPssKb` | {'int': 6113} |
| `sessionSyncPssKb` | {'int': 6113} |
| `supervisorPssKb` | {'int': 6113} |
| `uaGovernorPssKb` | {'int': 6113} |
| `unrecognizedNodeProcesses` | {'int': 6113} |
| `unrecognizedNodePssKb` | {'int': 6113} |
| `webBotAuthPssKb` | {'int': 6113} |
| `windowRouterPssKb` | {'int': 6113} |
| `xfcePanelPssKb` | {'int': 6113} |
| `xvfbPssKb` | {'int': 6113} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1365} |
| `kind` | {'str': 1365} |
| `source` | {'str': 1365} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6113 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
