# sandbox_telemetry_parse — 2026-12-18 07:48:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5595026 lines=12137
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5456 |
| `process_role_sample` | 5456 |
| `store_fuse_start` | 1215 |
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
| `chromeBrowserPssKb` | {'int': 5456} |
| `chromeGpuPssKb` | {'int': 5456} |
| `chromeOtherPssKb` | {'int': 5456} |
| `chromeProcesses` | {'int': 5456} |
| `chromeProfiles` | {'int': 5456} |
| `chromeRendererMaxPssKb` | {'int': 5456} |
| `chromeRendererPssKb` | {'int': 5456} |
| `chromeRenderers` | {'int': 5456} |
| `chromeTabs` | {'int': 5456} |
| `chromeTabsProbedProfiles` | {'int': 5456} |
| `chromeUtilityPssKb` | {'int': 5456} |
| `desktopPssKb` | {'int': 5456} |
| `hostPssKb` | {'int': 5456} |
| `kind` | {'str': 5456} |
| `memAvailableKb` | {'int': 5456} |
| `memTotalKb` | {'int': 5456} |
| `otherPssKb` | {'int': 5456} |
| `processes` | {'int': 5456} |
| `pssFallbackProcesses` | {'int': 5456} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5456} |
| `boundedLogPssKb` | {'int': 5456} |
| `boxNodeOtherPssKb` | {'int': 5456} |
| `cookiePersistPssKb` | {'int': 5456} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5456} |
| `execDaemonWindowProcesses` | {'int': 5456} |
| `execDaemonWindowPssKb` | {'int': 5456} |
| `kind` | {'str': 5456} |
| `playwrightServerPssKb` | {'int': 5456} |
| `playwrightWorkerPssKb` | {'int': 5456} |
| `sandHostPssKb` | {'int': 5456} |
| `sessionSyncPssKb` | {'int': 5456} |
| `supervisorPssKb` | {'int': 5456} |
| `uaGovernorPssKb` | {'int': 5456} |
| `unrecognizedNodeProcesses` | {'int': 5456} |
| `unrecognizedNodePssKb` | {'int': 5456} |
| `webBotAuthPssKb` | {'int': 5456} |
| `windowRouterPssKb` | {'int': 5456} |
| `xfcePanelPssKb` | {'int': 5456} |
| `xvfbPssKb` | {'int': 5456} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1215} |
| `kind` | {'str': 1215} |
| `source` | {'str': 1215} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5456 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
