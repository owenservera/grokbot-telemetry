# sandbox_telemetry_parse — 2026-12-22 02:14:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7135690 lines=15474
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6963 |
| `process_role_sample` | 6963 |
| `store_fuse_start` | 1536 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6963} |
| `chromeGpuPssKb` | {'int': 6963} |
| `chromeOtherPssKb` | {'int': 6963} |
| `chromeProcesses` | {'int': 6963} |
| `chromeProfiles` | {'int': 6963} |
| `chromeRendererMaxPssKb` | {'int': 6963} |
| `chromeRendererPssKb` | {'int': 6963} |
| `chromeRenderers` | {'int': 6963} |
| `chromeTabs` | {'int': 6963} |
| `chromeTabsProbedProfiles` | {'int': 6963} |
| `chromeUtilityPssKb` | {'int': 6963} |
| `desktopPssKb` | {'int': 6963} |
| `hostPssKb` | {'int': 6963} |
| `kind` | {'str': 6963} |
| `memAvailableKb` | {'int': 6963} |
| `memTotalKb` | {'int': 6963} |
| `otherPssKb` | {'int': 6963} |
| `processes` | {'int': 6963} |
| `pssFallbackProcesses` | {'int': 6963} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6963} |
| `boundedLogPssKb` | {'int': 6963} |
| `boxNodeOtherPssKb` | {'int': 6963} |
| `cookiePersistPssKb` | {'int': 6963} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6963} |
| `execDaemonWindowProcesses` | {'int': 6963} |
| `execDaemonWindowPssKb` | {'int': 6963} |
| `kind` | {'str': 6963} |
| `playwrightServerPssKb` | {'int': 6963} |
| `playwrightWorkerPssKb` | {'int': 6963} |
| `sandHostPssKb` | {'int': 6963} |
| `sessionSyncPssKb` | {'int': 6963} |
| `supervisorPssKb` | {'int': 6963} |
| `uaGovernorPssKb` | {'int': 6963} |
| `unrecognizedNodeProcesses` | {'int': 6963} |
| `unrecognizedNodePssKb` | {'int': 6963} |
| `webBotAuthPssKb` | {'int': 6963} |
| `windowRouterPssKb` | {'int': 6963} |
| `xfcePanelPssKb` | {'int': 6963} |
| `xvfbPssKb` | {'int': 6963} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1536} |
| `kind` | {'str': 1536} |
| `source` | {'str': 1536} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6963 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
