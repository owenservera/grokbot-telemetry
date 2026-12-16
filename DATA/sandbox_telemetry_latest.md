# sandbox_telemetry_parse — 2026-12-16 10:04:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3522445 lines=7699
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3434 |
| `process_role_sample` | 3434 |
| `store_fuse_start` | 821 |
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
| `chromeBrowserPssKb` | {'int': 3434} |
| `chromeGpuPssKb` | {'int': 3434} |
| `chromeOtherPssKb` | {'int': 3434} |
| `chromeProcesses` | {'int': 3434} |
| `chromeProfiles` | {'int': 3434} |
| `chromeRendererMaxPssKb` | {'int': 3434} |
| `chromeRendererPssKb` | {'int': 3434} |
| `chromeRenderers` | {'int': 3434} |
| `chromeTabs` | {'int': 3434} |
| `chromeTabsProbedProfiles` | {'int': 3434} |
| `chromeUtilityPssKb` | {'int': 3434} |
| `desktopPssKb` | {'int': 3434} |
| `hostPssKb` | {'int': 3434} |
| `kind` | {'str': 3434} |
| `memAvailableKb` | {'int': 3434} |
| `memTotalKb` | {'int': 3434} |
| `otherPssKb` | {'int': 3434} |
| `processes` | {'int': 3434} |
| `pssFallbackProcesses` | {'int': 3434} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3434} |
| `boundedLogPssKb` | {'int': 3434} |
| `boxNodeOtherPssKb` | {'int': 3434} |
| `cookiePersistPssKb` | {'int': 3434} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3434} |
| `execDaemonWindowProcesses` | {'int': 3434} |
| `execDaemonWindowPssKb` | {'int': 3434} |
| `kind` | {'str': 3434} |
| `playwrightServerPssKb` | {'int': 3434} |
| `playwrightWorkerPssKb` | {'int': 3434} |
| `sandHostPssKb` | {'int': 3434} |
| `sessionSyncPssKb` | {'int': 3434} |
| `supervisorPssKb` | {'int': 3434} |
| `uaGovernorPssKb` | {'int': 3434} |
| `unrecognizedNodeProcesses` | {'int': 3434} |
| `unrecognizedNodePssKb` | {'int': 3434} |
| `webBotAuthPssKb` | {'int': 3434} |
| `windowRouterPssKb` | {'int': 3434} |
| `xfcePanelPssKb` | {'int': 3434} |
| `xvfbPssKb` | {'int': 3434} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 821} |
| `kind` | {'str': 821} |
| `source` | {'str': 821} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3434 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
