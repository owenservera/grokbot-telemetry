# sandbox_telemetry_parse — 2026-12-22 05:11:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7262491 lines=15750
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7087 |
| `process_role_sample` | 7087 |
| `store_fuse_start` | 1564 |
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
| `chromeBrowserPssKb` | {'int': 7087} |
| `chromeGpuPssKb` | {'int': 7087} |
| `chromeOtherPssKb` | {'int': 7087} |
| `chromeProcesses` | {'int': 7087} |
| `chromeProfiles` | {'int': 7087} |
| `chromeRendererMaxPssKb` | {'int': 7087} |
| `chromeRendererPssKb` | {'int': 7087} |
| `chromeRenderers` | {'int': 7087} |
| `chromeTabs` | {'int': 7087} |
| `chromeTabsProbedProfiles` | {'int': 7087} |
| `chromeUtilityPssKb` | {'int': 7087} |
| `desktopPssKb` | {'int': 7087} |
| `hostPssKb` | {'int': 7087} |
| `kind` | {'str': 7087} |
| `memAvailableKb` | {'int': 7087} |
| `memTotalKb` | {'int': 7087} |
| `otherPssKb` | {'int': 7087} |
| `processes` | {'int': 7087} |
| `pssFallbackProcesses` | {'int': 7087} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7087} |
| `boundedLogPssKb` | {'int': 7087} |
| `boxNodeOtherPssKb` | {'int': 7087} |
| `cookiePersistPssKb` | {'int': 7087} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7087} |
| `execDaemonWindowProcesses` | {'int': 7087} |
| `execDaemonWindowPssKb` | {'int': 7087} |
| `kind` | {'str': 7087} |
| `playwrightServerPssKb` | {'int': 7087} |
| `playwrightWorkerPssKb` | {'int': 7087} |
| `sandHostPssKb` | {'int': 7087} |
| `sessionSyncPssKb` | {'int': 7087} |
| `supervisorPssKb` | {'int': 7087} |
| `uaGovernorPssKb` | {'int': 7087} |
| `unrecognizedNodeProcesses` | {'int': 7087} |
| `unrecognizedNodePssKb` | {'int': 7087} |
| `webBotAuthPssKb` | {'int': 7087} |
| `windowRouterPssKb` | {'int': 7087} |
| `xfcePanelPssKb` | {'int': 7087} |
| `xvfbPssKb` | {'int': 7087} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1564} |
| `kind` | {'str': 1564} |
| `source` | {'str': 1564} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7087 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
