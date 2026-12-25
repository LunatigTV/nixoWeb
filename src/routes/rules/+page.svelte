<script lang="ts">
    import {title} from '#lib/titleStore';
    import sections from '#lib/rules.json';
    import TextPageLayout from '#lib/components/textpage-layout.svelte';
    import {Card, CardContent, CardHeader, CardTitle} from "#lib/components/ui/card";
    import {Separator} from "#lib/components/ui/separator";

    title.set('Regeln');
</script>

<TextPageLayout
        title="Serverregeln"
        subtitle="Bitte lies die Regeln aufmerksam durch, um ein faires Miteinander zu gewährleisten."
>
    {#each sections as section, sectionIndex}
        <Card>
            <CardHeader>
                <CardTitle class="text-lg font-semibold">
                    {sectionIndex + 1}. {section.title}
                </CardTitle>
            </CardHeader>

            <Separator orientation="horizontal" class="w-full sm:mx-auto"/>

            <CardContent>
                <ul class="space-y-3">
                    {#each section.rules as rule, ruleIndex}
                        <li class="flex items-baseline gap-3 leading-relaxed">
						<span class="shrink-0 font-mono text-xs font-semibold">
							{sectionIndex + 1}.{ruleIndex + 1}
						</span>
                            <span>{rule}</span>
                        </li>
                    {/each}
                </ul>
            </CardContent>

        </Card>
    {/each}

    {#snippet footerNotice()}
        <Card class="mt-8 rounded-xl border-2 border-border bg-muted p-5 text-center">
            <p class="text-sm font-medium">Bestätige dein Einverständnis direkt auf dem Server:</p>
            <div class="mt-2 inline-flex items-center gap-2 rounded-lg px-4 py-2 font-mono text-sm text-primary">
                <span>/rules accept</span>
            </div>
        </Card>
    {/snippet}
</TextPageLayout>