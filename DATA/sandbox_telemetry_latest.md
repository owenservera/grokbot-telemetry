# sandbox_telemetry_parse — 2026-12-22 12:27:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7554542 lines=16388
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7371 |
| `process_role_sample` | 7371 |
| `store_fuse_start` | 1634 |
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
| `chromeBrowserPssKb` | {'int': 7371} |
| `chromeGpuPssKb` | {'int': 7371} |
| `chromeOtherPssKb` | {'int': 7371} |
| `chromeProcesses` | {'int': 7371} |
| `chromeProfiles` | {'int': 7371} |
| `chromeRendererMaxPssKb` | {'int': 7371} |
| `chromeRendererPssKb` | {'int': 7371} |
| `chromeRenderers` | {'int': 7371} |
| `chromeTabs` | {'int': 7371} |
| `chromeTabsProbedProfiles` | {'int': 7371} |
| `chromeUtilityPssKb` | {'int': 7371} |
| `desktopPssKb` | {'int': 7371} |
| `hostPssKb` | {'int': 7371} |
| `kind` | {'str': 7371} |
| `memAvailableKb` | {'int': 7371} |
| `memTotalKb` | {'int': 7371} |
| `otherPssKb` | {'int': 7371} |
| `processes` | {'int': 7371} |
| `pssFallbackProcesses` | {'int': 7371} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7371} |
| `boundedLogPssKb` | {'int': 7371} |
| `boxNodeOtherPssKb` | {'int': 7371} |
| `cookiePersistPssKb` | {'int': 7371} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7371} |
| `execDaemonWindowProcesses` | {'int': 7371} |
| `execDaemonWindowPssKb` | {'int': 7371} |
| `kind` | {'str': 7371} |
| `playwrightServerPssKb` | {'int': 7371} |
| `playwrightWorkerPssKb` | {'int': 7371} |
| `sandHostPssKb` | {'int': 7371} |
| `sessionSyncPssKb` | {'int': 7371} |
| `supervisorPssKb` | {'int': 7371} |
| `uaGovernorPssKb` | {'int': 7371} |
| `unrecognizedNodeProcesses` | {'int': 7371} |
| `unrecognizedNodePssKb` | {'int': 7371} |
| `webBotAuthPssKb` | {'int': 7371} |
| `windowRouterPssKb` | {'int': 7371} |
| `xfcePanelPssKb` | {'int': 7371} |
| `xvfbPssKb` | {'int': 7371} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1634} |
| `kind` | {'str': 1634} |
| `source` | {'str': 1634} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7371 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
