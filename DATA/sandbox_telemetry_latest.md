# sandbox_telemetry_parse — 2026-12-18 02:54:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5374633 lines=11663
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5240 |
| `process_role_sample` | 5240 |
| `store_fuse_start` | 1173 |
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
| `chromeBrowserPssKb` | {'int': 5240} |
| `chromeGpuPssKb` | {'int': 5240} |
| `chromeOtherPssKb` | {'int': 5240} |
| `chromeProcesses` | {'int': 5240} |
| `chromeProfiles` | {'int': 5240} |
| `chromeRendererMaxPssKb` | {'int': 5240} |
| `chromeRendererPssKb` | {'int': 5240} |
| `chromeRenderers` | {'int': 5240} |
| `chromeTabs` | {'int': 5240} |
| `chromeTabsProbedProfiles` | {'int': 5240} |
| `chromeUtilityPssKb` | {'int': 5240} |
| `desktopPssKb` | {'int': 5240} |
| `hostPssKb` | {'int': 5240} |
| `kind` | {'str': 5240} |
| `memAvailableKb` | {'int': 5240} |
| `memTotalKb` | {'int': 5240} |
| `otherPssKb` | {'int': 5240} |
| `processes` | {'int': 5240} |
| `pssFallbackProcesses` | {'int': 5240} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5240} |
| `boundedLogPssKb` | {'int': 5240} |
| `boxNodeOtherPssKb` | {'int': 5240} |
| `cookiePersistPssKb` | {'int': 5240} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5240} |
| `execDaemonWindowProcesses` | {'int': 5240} |
| `execDaemonWindowPssKb` | {'int': 5240} |
| `kind` | {'str': 5240} |
| `playwrightServerPssKb` | {'int': 5240} |
| `playwrightWorkerPssKb` | {'int': 5240} |
| `sandHostPssKb` | {'int': 5240} |
| `sessionSyncPssKb` | {'int': 5240} |
| `supervisorPssKb` | {'int': 5240} |
| `uaGovernorPssKb` | {'int': 5240} |
| `unrecognizedNodeProcesses` | {'int': 5240} |
| `unrecognizedNodePssKb` | {'int': 5240} |
| `webBotAuthPssKb` | {'int': 5240} |
| `windowRouterPssKb` | {'int': 5240} |
| `xfcePanelPssKb` | {'int': 5240} |
| `xvfbPssKb` | {'int': 5240} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1173} |
| `kind` | {'str': 1173} |
| `source` | {'str': 1173} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5240 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
