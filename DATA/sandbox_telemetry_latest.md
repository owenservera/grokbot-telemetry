# sandbox_telemetry_parse — 2026-12-16 21:25:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4033759 lines=8786
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3933 |
| `process_role_sample` | 3933 |
| `store_fuse_start` | 910 |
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
| `chromeBrowserPssKb` | {'int': 3933} |
| `chromeGpuPssKb` | {'int': 3933} |
| `chromeOtherPssKb` | {'int': 3933} |
| `chromeProcesses` | {'int': 3933} |
| `chromeProfiles` | {'int': 3933} |
| `chromeRendererMaxPssKb` | {'int': 3933} |
| `chromeRendererPssKb` | {'int': 3933} |
| `chromeRenderers` | {'int': 3933} |
| `chromeTabs` | {'int': 3933} |
| `chromeTabsProbedProfiles` | {'int': 3933} |
| `chromeUtilityPssKb` | {'int': 3933} |
| `desktopPssKb` | {'int': 3933} |
| `hostPssKb` | {'int': 3933} |
| `kind` | {'str': 3933} |
| `memAvailableKb` | {'int': 3933} |
| `memTotalKb` | {'int': 3933} |
| `otherPssKb` | {'int': 3933} |
| `processes` | {'int': 3933} |
| `pssFallbackProcesses` | {'int': 3933} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3933} |
| `boundedLogPssKb` | {'int': 3933} |
| `boxNodeOtherPssKb` | {'int': 3933} |
| `cookiePersistPssKb` | {'int': 3933} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3933} |
| `execDaemonWindowProcesses` | {'int': 3933} |
| `execDaemonWindowPssKb` | {'int': 3933} |
| `kind` | {'str': 3933} |
| `playwrightServerPssKb` | {'int': 3933} |
| `playwrightWorkerPssKb` | {'int': 3933} |
| `sandHostPssKb` | {'int': 3933} |
| `sessionSyncPssKb` | {'int': 3933} |
| `supervisorPssKb` | {'int': 3933} |
| `uaGovernorPssKb` | {'int': 3933} |
| `unrecognizedNodeProcesses` | {'int': 3933} |
| `unrecognizedNodePssKb` | {'int': 3933} |
| `webBotAuthPssKb` | {'int': 3933} |
| `windowRouterPssKb` | {'int': 3933} |
| `xfcePanelPssKb` | {'int': 3933} |
| `xvfbPssKb` | {'int': 3933} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 910} |
| `kind` | {'str': 910} |
| `source` | {'str': 910} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3933 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
