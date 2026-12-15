# sandbox_telemetry_parse — 2026-12-15 19:44:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2896028 lines=6352
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2824 |
| `process_role_sample` | 2824 |
| `store_fuse_start` | 694 |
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
| `chromeBrowserPssKb` | {'int': 2824} |
| `chromeGpuPssKb` | {'int': 2824} |
| `chromeOtherPssKb` | {'int': 2824} |
| `chromeProcesses` | {'int': 2824} |
| `chromeProfiles` | {'int': 2824} |
| `chromeRendererMaxPssKb` | {'int': 2824} |
| `chromeRendererPssKb` | {'int': 2824} |
| `chromeRenderers` | {'int': 2824} |
| `chromeTabs` | {'int': 2824} |
| `chromeTabsProbedProfiles` | {'int': 2824} |
| `chromeUtilityPssKb` | {'int': 2824} |
| `desktopPssKb` | {'int': 2824} |
| `hostPssKb` | {'int': 2824} |
| `kind` | {'str': 2824} |
| `memAvailableKb` | {'int': 2824} |
| `memTotalKb` | {'int': 2824} |
| `otherPssKb` | {'int': 2824} |
| `processes` | {'int': 2824} |
| `pssFallbackProcesses` | {'int': 2824} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2824} |
| `boundedLogPssKb` | {'int': 2824} |
| `boxNodeOtherPssKb` | {'int': 2824} |
| `cookiePersistPssKb` | {'int': 2824} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2824} |
| `execDaemonWindowProcesses` | {'int': 2824} |
| `execDaemonWindowPssKb` | {'int': 2824} |
| `kind` | {'str': 2824} |
| `playwrightServerPssKb` | {'int': 2824} |
| `playwrightWorkerPssKb` | {'int': 2824} |
| `sandHostPssKb` | {'int': 2824} |
| `sessionSyncPssKb` | {'int': 2824} |
| `supervisorPssKb` | {'int': 2824} |
| `uaGovernorPssKb` | {'int': 2824} |
| `unrecognizedNodeProcesses` | {'int': 2824} |
| `unrecognizedNodePssKb` | {'int': 2824} |
| `webBotAuthPssKb` | {'int': 2824} |
| `windowRouterPssKb` | {'int': 2824} |
| `xfcePanelPssKb` | {'int': 2824} |
| `xvfbPssKb` | {'int': 2824} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 694} |
| `kind` | {'str': 694} |
| `source` | {'str': 694} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2824 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
