# sandbox_telemetry_parse — 2026-12-17 09:37:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4609156 lines=10016
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4494 |
| `process_role_sample` | 4494 |
| `store_fuse_start` | 1018 |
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
| `chromeBrowserPssKb` | {'int': 4494} |
| `chromeGpuPssKb` | {'int': 4494} |
| `chromeOtherPssKb` | {'int': 4494} |
| `chromeProcesses` | {'int': 4494} |
| `chromeProfiles` | {'int': 4494} |
| `chromeRendererMaxPssKb` | {'int': 4494} |
| `chromeRendererPssKb` | {'int': 4494} |
| `chromeRenderers` | {'int': 4494} |
| `chromeTabs` | {'int': 4494} |
| `chromeTabsProbedProfiles` | {'int': 4494} |
| `chromeUtilityPssKb` | {'int': 4494} |
| `desktopPssKb` | {'int': 4494} |
| `hostPssKb` | {'int': 4494} |
| `kind` | {'str': 4494} |
| `memAvailableKb` | {'int': 4494} |
| `memTotalKb` | {'int': 4494} |
| `otherPssKb` | {'int': 4494} |
| `processes` | {'int': 4494} |
| `pssFallbackProcesses` | {'int': 4494} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4494} |
| `boundedLogPssKb` | {'int': 4494} |
| `boxNodeOtherPssKb` | {'int': 4494} |
| `cookiePersistPssKb` | {'int': 4494} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4494} |
| `execDaemonWindowProcesses` | {'int': 4494} |
| `execDaemonWindowPssKb` | {'int': 4494} |
| `kind` | {'str': 4494} |
| `playwrightServerPssKb` | {'int': 4494} |
| `playwrightWorkerPssKb` | {'int': 4494} |
| `sandHostPssKb` | {'int': 4494} |
| `sessionSyncPssKb` | {'int': 4494} |
| `supervisorPssKb` | {'int': 4494} |
| `uaGovernorPssKb` | {'int': 4494} |
| `unrecognizedNodeProcesses` | {'int': 4494} |
| `unrecognizedNodePssKb` | {'int': 4494} |
| `webBotAuthPssKb` | {'int': 4494} |
| `windowRouterPssKb` | {'int': 4494} |
| `xfcePanelPssKb` | {'int': 4494} |
| `xvfbPssKb` | {'int': 4494} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1018} |
| `kind` | {'str': 1018} |
| `source` | {'str': 1018} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4494 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
