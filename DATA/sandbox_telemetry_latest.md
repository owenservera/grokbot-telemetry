# sandbox_telemetry_parse — 2026-12-17 03:33:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4320894 lines=9399
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4213 |
| `process_role_sample` | 4213 |
| `store_fuse_start` | 963 |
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
| `chromeBrowserPssKb` | {'int': 4213} |
| `chromeGpuPssKb` | {'int': 4213} |
| `chromeOtherPssKb` | {'int': 4213} |
| `chromeProcesses` | {'int': 4213} |
| `chromeProfiles` | {'int': 4213} |
| `chromeRendererMaxPssKb` | {'int': 4213} |
| `chromeRendererPssKb` | {'int': 4213} |
| `chromeRenderers` | {'int': 4213} |
| `chromeTabs` | {'int': 4213} |
| `chromeTabsProbedProfiles` | {'int': 4213} |
| `chromeUtilityPssKb` | {'int': 4213} |
| `desktopPssKb` | {'int': 4213} |
| `hostPssKb` | {'int': 4213} |
| `kind` | {'str': 4213} |
| `memAvailableKb` | {'int': 4213} |
| `memTotalKb` | {'int': 4213} |
| `otherPssKb` | {'int': 4213} |
| `processes` | {'int': 4213} |
| `pssFallbackProcesses` | {'int': 4213} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4213} |
| `boundedLogPssKb` | {'int': 4213} |
| `boxNodeOtherPssKb` | {'int': 4213} |
| `cookiePersistPssKb` | {'int': 4213} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4213} |
| `execDaemonWindowProcesses` | {'int': 4213} |
| `execDaemonWindowPssKb` | {'int': 4213} |
| `kind` | {'str': 4213} |
| `playwrightServerPssKb` | {'int': 4213} |
| `playwrightWorkerPssKb` | {'int': 4213} |
| `sandHostPssKb` | {'int': 4213} |
| `sessionSyncPssKb` | {'int': 4213} |
| `supervisorPssKb` | {'int': 4213} |
| `uaGovernorPssKb` | {'int': 4213} |
| `unrecognizedNodeProcesses` | {'int': 4213} |
| `unrecognizedNodePssKb` | {'int': 4213} |
| `webBotAuthPssKb` | {'int': 4213} |
| `windowRouterPssKb` | {'int': 4213} |
| `xfcePanelPssKb` | {'int': 4213} |
| `xvfbPssKb` | {'int': 4213} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 963} |
| `kind` | {'str': 963} |
| `source` | {'str': 963} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4213 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
