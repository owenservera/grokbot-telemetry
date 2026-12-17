# sandbox_telemetry_parse — 2026-12-17 16:11:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4905919 lines=10655
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4783 |
| `process_role_sample` | 4783 |
| `store_fuse_start` | 1079 |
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
| `chromeBrowserPssKb` | {'int': 4783} |
| `chromeGpuPssKb` | {'int': 4783} |
| `chromeOtherPssKb` | {'int': 4783} |
| `chromeProcesses` | {'int': 4783} |
| `chromeProfiles` | {'int': 4783} |
| `chromeRendererMaxPssKb` | {'int': 4783} |
| `chromeRendererPssKb` | {'int': 4783} |
| `chromeRenderers` | {'int': 4783} |
| `chromeTabs` | {'int': 4783} |
| `chromeTabsProbedProfiles` | {'int': 4783} |
| `chromeUtilityPssKb` | {'int': 4783} |
| `desktopPssKb` | {'int': 4783} |
| `hostPssKb` | {'int': 4783} |
| `kind` | {'str': 4783} |
| `memAvailableKb` | {'int': 4783} |
| `memTotalKb` | {'int': 4783} |
| `otherPssKb` | {'int': 4783} |
| `processes` | {'int': 4783} |
| `pssFallbackProcesses` | {'int': 4783} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4783} |
| `boundedLogPssKb` | {'int': 4783} |
| `boxNodeOtherPssKb` | {'int': 4783} |
| `cookiePersistPssKb` | {'int': 4783} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4783} |
| `execDaemonWindowProcesses` | {'int': 4783} |
| `execDaemonWindowPssKb` | {'int': 4783} |
| `kind` | {'str': 4783} |
| `playwrightServerPssKb` | {'int': 4783} |
| `playwrightWorkerPssKb` | {'int': 4783} |
| `sandHostPssKb` | {'int': 4783} |
| `sessionSyncPssKb` | {'int': 4783} |
| `supervisorPssKb` | {'int': 4783} |
| `uaGovernorPssKb` | {'int': 4783} |
| `unrecognizedNodeProcesses` | {'int': 4783} |
| `unrecognizedNodePssKb` | {'int': 4783} |
| `webBotAuthPssKb` | {'int': 4783} |
| `windowRouterPssKb` | {'int': 4783} |
| `xfcePanelPssKb` | {'int': 4783} |
| `xvfbPssKb` | {'int': 4783} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1079} |
| `kind` | {'str': 1079} |
| `source` | {'str': 1079} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4783 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
