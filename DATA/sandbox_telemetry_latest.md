# sandbox_telemetry_parse — 2026-12-22 13:59:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7619153 lines=16526
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7434 |
| `process_role_sample` | 7434 |
| `store_fuse_start` | 1646 |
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
| `chromeBrowserPssKb` | {'int': 7434} |
| `chromeGpuPssKb` | {'int': 7434} |
| `chromeOtherPssKb` | {'int': 7434} |
| `chromeProcesses` | {'int': 7434} |
| `chromeProfiles` | {'int': 7434} |
| `chromeRendererMaxPssKb` | {'int': 7434} |
| `chromeRendererPssKb` | {'int': 7434} |
| `chromeRenderers` | {'int': 7434} |
| `chromeTabs` | {'int': 7434} |
| `chromeTabsProbedProfiles` | {'int': 7434} |
| `chromeUtilityPssKb` | {'int': 7434} |
| `desktopPssKb` | {'int': 7434} |
| `hostPssKb` | {'int': 7434} |
| `kind` | {'str': 7434} |
| `memAvailableKb` | {'int': 7434} |
| `memTotalKb` | {'int': 7434} |
| `otherPssKb` | {'int': 7434} |
| `processes` | {'int': 7434} |
| `pssFallbackProcesses` | {'int': 7434} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7434} |
| `boundedLogPssKb` | {'int': 7434} |
| `boxNodeOtherPssKb` | {'int': 7434} |
| `cookiePersistPssKb` | {'int': 7434} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7434} |
| `execDaemonWindowProcesses` | {'int': 7434} |
| `execDaemonWindowPssKb` | {'int': 7434} |
| `kind` | {'str': 7434} |
| `playwrightServerPssKb` | {'int': 7434} |
| `playwrightWorkerPssKb` | {'int': 7434} |
| `sandHostPssKb` | {'int': 7434} |
| `sessionSyncPssKb` | {'int': 7434} |
| `supervisorPssKb` | {'int': 7434} |
| `uaGovernorPssKb` | {'int': 7434} |
| `unrecognizedNodeProcesses` | {'int': 7434} |
| `unrecognizedNodePssKb` | {'int': 7434} |
| `webBotAuthPssKb` | {'int': 7434} |
| `windowRouterPssKb` | {'int': 7434} |
| `xfcePanelPssKb` | {'int': 7434} |
| `xvfbPssKb` | {'int': 7434} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1646} |
| `kind` | {'str': 1646} |
| `source` | {'str': 1646} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7434 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
