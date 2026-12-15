# sandbox_telemetry_parse — 2026-12-15 12:02:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2566817 lines=5635
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2504 |
| `process_role_sample` | 2504 |
| `store_fuse_start` | 619 |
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
| `chromeBrowserPssKb` | {'int': 2504} |
| `chromeGpuPssKb` | {'int': 2504} |
| `chromeOtherPssKb` | {'int': 2504} |
| `chromeProcesses` | {'int': 2504} |
| `chromeProfiles` | {'int': 2504} |
| `chromeRendererMaxPssKb` | {'int': 2504} |
| `chromeRendererPssKb` | {'int': 2504} |
| `chromeRenderers` | {'int': 2504} |
| `chromeTabs` | {'int': 2504} |
| `chromeTabsProbedProfiles` | {'int': 2504} |
| `chromeUtilityPssKb` | {'int': 2504} |
| `desktopPssKb` | {'int': 2504} |
| `hostPssKb` | {'int': 2504} |
| `kind` | {'str': 2504} |
| `memAvailableKb` | {'int': 2504} |
| `memTotalKb` | {'int': 2504} |
| `otherPssKb` | {'int': 2504} |
| `processes` | {'int': 2504} |
| `pssFallbackProcesses` | {'int': 2504} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2504} |
| `boundedLogPssKb` | {'int': 2504} |
| `boxNodeOtherPssKb` | {'int': 2504} |
| `cookiePersistPssKb` | {'int': 2504} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2504} |
| `execDaemonWindowProcesses` | {'int': 2504} |
| `execDaemonWindowPssKb` | {'int': 2504} |
| `kind` | {'str': 2504} |
| `playwrightServerPssKb` | {'int': 2504} |
| `playwrightWorkerPssKb` | {'int': 2504} |
| `sandHostPssKb` | {'int': 2504} |
| `sessionSyncPssKb` | {'int': 2504} |
| `supervisorPssKb` | {'int': 2504} |
| `uaGovernorPssKb` | {'int': 2504} |
| `unrecognizedNodeProcesses` | {'int': 2504} |
| `unrecognizedNodePssKb` | {'int': 2504} |
| `webBotAuthPssKb` | {'int': 2504} |
| `windowRouterPssKb` | {'int': 2504} |
| `xfcePanelPssKb` | {'int': 2504} |
| `xvfbPssKb` | {'int': 2504} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 619} |
| `kind` | {'str': 619} |
| `source` | {'str': 619} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2504 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
