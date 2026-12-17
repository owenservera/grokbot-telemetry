# sandbox_telemetry_parse — 2026-12-17 22:15:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5176023 lines=11238
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5046 |
| `process_role_sample` | 5046 |
| `store_fuse_start` | 1136 |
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
| `chromeBrowserPssKb` | {'int': 5046} |
| `chromeGpuPssKb` | {'int': 5046} |
| `chromeOtherPssKb` | {'int': 5046} |
| `chromeProcesses` | {'int': 5046} |
| `chromeProfiles` | {'int': 5046} |
| `chromeRendererMaxPssKb` | {'int': 5046} |
| `chromeRendererPssKb` | {'int': 5046} |
| `chromeRenderers` | {'int': 5046} |
| `chromeTabs` | {'int': 5046} |
| `chromeTabsProbedProfiles` | {'int': 5046} |
| `chromeUtilityPssKb` | {'int': 5046} |
| `desktopPssKb` | {'int': 5046} |
| `hostPssKb` | {'int': 5046} |
| `kind` | {'str': 5046} |
| `memAvailableKb` | {'int': 5046} |
| `memTotalKb` | {'int': 5046} |
| `otherPssKb` | {'int': 5046} |
| `processes` | {'int': 5046} |
| `pssFallbackProcesses` | {'int': 5046} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5046} |
| `boundedLogPssKb` | {'int': 5046} |
| `boxNodeOtherPssKb` | {'int': 5046} |
| `cookiePersistPssKb` | {'int': 5046} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5046} |
| `execDaemonWindowProcesses` | {'int': 5046} |
| `execDaemonWindowPssKb` | {'int': 5046} |
| `kind` | {'str': 5046} |
| `playwrightServerPssKb` | {'int': 5046} |
| `playwrightWorkerPssKb` | {'int': 5046} |
| `sandHostPssKb` | {'int': 5046} |
| `sessionSyncPssKb` | {'int': 5046} |
| `supervisorPssKb` | {'int': 5046} |
| `uaGovernorPssKb` | {'int': 5046} |
| `unrecognizedNodeProcesses` | {'int': 5046} |
| `unrecognizedNodePssKb` | {'int': 5046} |
| `webBotAuthPssKb` | {'int': 5046} |
| `windowRouterPssKb` | {'int': 5046} |
| `xfcePanelPssKb` | {'int': 5046} |
| `xvfbPssKb` | {'int': 5046} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1136} |
| `kind` | {'str': 1136} |
| `source` | {'str': 1136} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5046 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
